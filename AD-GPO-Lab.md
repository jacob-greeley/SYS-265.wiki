# SYS-255 Tech Journal — AD Group Policy & Software Deployment

**Name:** Jacob Greeley  
**Date:** March 2, 2026  
**Lab:** AD GPO + Software Deployment  

---

## Overview

In this lab I configured Active Directory Organizational Units (OUs) using PowerShell, set up a network software share, created a Group Policy Object (GPO) to deploy PuTTY across the domain, and validated the installation via Event Viewer and PowerShell.

**Environment:**
- Domain: `jacob.local`
- Domain Controller: `ad01-jacob`
- Management Machine: `mgmt01-jacob`
- Workstation: `wks01-jacob`
- Named Account: `jacob.greeley`

---

## GitHub Repository

All scripts for this lab are stored in my SYS-265 GitHub repository.

**Clone the full repo:**
```powershell
git clone https://github.com/jacob-greeley/SYS-265
cd SYS-265
cd "AD - GPO LAB"
```

**If git is not recognized in a new PSSession, re-add it to PATH:**
```powershell
$env:Path += ";C:\Program Files\Git\cmd"
```

**To make git permanently available on AD01 (run once):**
```powershell
[System.Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\Program Files\Git\cmd", "Machine")
```

> **Note:** `git clone` output appears red in a PSSession because git writes progress to stderr, which PowerShell colors red. This does not mean it failed — check with `Get-ChildItem SYS-265` to confirm it cloned successfully.

---

## Creating an OU via PowerShell

Using the `New-ADOrganizationalUnit` cmdlet, I created a new OU called **Software Deploy** directly under the domain root.

```powershell
Import-Module ActiveDirectory

$domain = "DC=jacob,DC=local"

New-ADOrganizationalUnit -Name "Software Deploy" -Path $domain
Write-Host "[+] Created 'Software Deploy' OU"
```

This is straightforward — `-Name` sets the OU name and `-Path` sets where in the AD hierarchy it gets placed.

---

## Moving Items to a New OU via PowerShell

After creating the OU, I moved both the WKS01-jacob computer object and the jacob.greeley user account into it using `Move-ADObject`.

```powershell
# Move computer object
$wks01 = Get-ADComputer -Identity "wks01-jacob"
Move-ADObject -Identity $wks01.DistinguishedName `
  -TargetPath "OU=Software Deploy,$domain"
Write-Host "[+] Moved wks01-jacob to Software Deploy"

# Move user account
$user = Get-ADUser -Identity "jacob.greeley"
Move-ADObject -Identity $user.DistinguishedName `
  -TargetPath "OU=Software Deploy,$domain"
Write-Host "[+] Moved jacob.greeley to Software Deploy"
```

The key here is using `.DistinguishedName` to get the full AD path of the object before moving it.

---

## Deleting an OU via PowerShell (and Issues)

Before deleting the **Test OU** (created via GUI first), I ran into an issue — by default, OUs in Active Directory are protected from accidental deletion. Trying to remove it directly throws an error.

**The fix** is to first disable that protection flag:

```powershell
$domain = "DC=jacob,DC=local"

Set-ADOrganizationalUnit -Identity "OU=Test OU,$domain" `
  -ProtectedFromAccidentalDeletion $false

Remove-ADOrganizationalUnit -Identity "OU=Test OU,$domain" -Confirm:$false
Write-Host "[+] Deleted Test OU"
```

**Issue encountered:** If you try to run the delete without first disabling `ProtectedFromAccidentalDeletion`, you get:

```
Remove-ADOrganizationalUnit : The object "OU=Test OU,DC=jacob,DC=local" 
cannot be deleted because it is protected from accidental deletion.
```

The `-Confirm:$false` flag suppresses the interactive confirmation prompt, which is important when running in scripts.

---

## Setting Up the Software Share

On `mgmt01-jacob`, I created a share called **Software** and placed the PuTTY .msi inside it so the GPO could access it via UNC path.

```powershell
$sharePath = "C:\Software"
$shareName = "Software"

New-Item -ItemType Directory -Path $sharePath -Force

New-SmbShare -Name $shareName -Path $sharePath `
  -ReadAccess "Domain Users" -FullAccess "Administrators"

# Required so computer accounts can access during GPO software install
Grant-SmbShareAccess -Name $shareName -AccountName "Everyone" -AccessRight Read -Force

# Set NTFS permissions
icacls $sharePath /grant "Everyone:(OI)(CI)R" /T
```

**Important lesson:** When GPO deploys software under Computer Configuration, it runs as the **computer account** (e.g., `WKS01-JACOB$`), not as the logged-in user. The share must grant access to Everyone — just Domain Users is not enough. This was the root cause of error `%%1612` during GPO deployment.

---

## Configuring the GPO

Via the Group Policy Management console on `mgmt01-jacob`:

1. Created a new GPO named **Deploy SW** linked to the **Software Deploy** OU
2. Edited the GPO: `Computer Configuration > Policies > Software Settings > Software Installation`
3. Added a new package pointing to the UNC path: `\\mgmt01-jacob\Software\putty-64bit-0.83-installer.msi`
4. Set deployment type to **Assigned**

> **Critical:** The package path must be a UNC network path, NOT a local path like `C:\Software\...`. WKS01 cannot access a local path on MGMT01.

Applied the GPO on `wks01-jacob`:

```powershell
gpupdate /force
```

Then performed a full reboot to allow Computer Configuration policies to apply at startup.

---

## Searching the Event Log Using PowerShell

After the GPO applied and PuTTY installed, I validated the install via PowerShell:

```powershell
Get-WinEvent -LogName System | Where-Object {
    $_.ProviderName -eq "Application Management Group Policy" -and
    $_.Message -like "*install*PuTTY*Deploy SW*succeeded*"
} | Select-Object TimeCreated, Id, LevelDisplayName, Message |
Format-List
```

This returns only the single install success event:

```
TimeCreated      : 3/2/2026
Id               : 302
LevelDisplayName : Information
Message          : The install of application PuTTY release 0.83 (64-bit) 
                   from policy Deploy SW succeeded.
```

`Get-WinEvent` is more powerful than the older `Get-EventLog` — it supports filtering by provider name and message content, making it easy to isolate specific events without digging through the GUI.

---

## Issues and Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| `git` not recognized in PSSession | PATH resets each new session | `$env:Path += ";C:\Program Files\Git\cmd"` or set permanently |
| `git clone` showed red errors | Git writes progress to stderr | Clone succeeded — verify with `Get-ChildItem` |
| OU deletion failed | OU protected from accidental deletion | Disable `ProtectedFromAccidentalDeletion` first |
| PuTTY not installing via GPO (%%1612) | Computer account blocked from share | Grant Everyone read on share and NTFS |
| Scripts blocked | PowerShell execution policy | `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force` |

---

## Key Commands Reference

```powershell
# Clone lab scripts
git clone https://github.com/jacob-greeley/SYS-265

# Create OU
New-ADOrganizationalUnit -Name "Name" -Path "DC=jacob,DC=local"

# Move AD object
Move-ADObject -Identity $obj.DistinguishedName -TargetPath "OU=Target,DC=jacob,DC=local"

# Delete OU safely
Set-ADOrganizationalUnit -Identity "OU=Name,DC=jacob,DC=local" -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity "OU=Name,DC=jacob,DC=local" -Confirm:$false

# Search event log
Get-WinEvent -LogName System | Where-Object {
    $_.ProviderName -eq "Source Name" -and
    $_.Message -like "*keyword*"
} | Select-Object TimeCreated, Id, LevelDisplayName, Message | Format-List

# Force GPO update and check results
gpupdate /force
gpresult /r

# Fix git PATH permanently on AD01
[System.Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\Program Files\Git\cmd", "Machine")
```
