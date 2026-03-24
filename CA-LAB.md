# Certificate Authorities, Certs & Windows Admin Center

> [!NOTE]
> According to Hughes (*Pro Active Directory Certificate Services*, Apress 2022), AD CS should **not** be installed directly on a domain controller — two separate member server VMs should be used instead. In this lab, the instructor had us install the Root CA on `ad01-jacob` (the DC) and the Sub-CA on `mgmt01-jacob` as a practical lab environment concession. This would not be best practice in production.

## Installing a Root CA

1. Add the AD CS role via Server Manager → Add Roles and Features
2. After install, select **Configure AD CS**
3. Select **CA** role service
4. Choose **Enterprise CA** → **Root CA**
5. Create a new private key (SHA512, 4096-bit)
6. Set a Common Name and validity period (7 years)
7. Complete configuration
8. Open Root CA properties → Copy the certificate to a shared directory in **DER format**

## Installing a Subordinate CA

1. Add the AD CS role, selecting **CA** and **CA Web Enrollment**
2. After install, select **Configure AD CS**
3. Choose **Enterprise CA** → **Subordinate CA**
4. Create a new private key (SHA512, 4096-bit)
5. Submit the generated cert request to the Root CA
6. Approve the request on the Root CA
7. Install the issued cert back on the Sub-CA to complete setup

## Creating a Custom Certificate Template

1. On the Sub-CA, open the CA console
2. Right-click **Certificate Templates** → **Manage**
3. Duplicate the **User** template → name it
4. Add the **Smart Card Logon** extension
5. Remove email references from the **Subject Name** tab
6. Under **Security**, grant Authenticated Users: Read, Enroll, Autoenroll
7. Back in the CA console → right-click **Certificate Templates** → **New** → **Certificate Template to Issue** → select your template

## Deploying Auto-Enrollment via GPO

1. Create a new GPO at the Domain level
2. Navigate to:
   ```
   User Configuration → Policies → Windows Settings → Security Settings → Public Key Policies
   ```
3. Enable **Certificate Services Client – Auto-Enrollment** → select all settings
4. On a workstation, force a GPO update and verify:
   ```powershell
   gpupdate /force
   gpresult /r
   ```
5. Open **mmc** → add the Certificates snap-in → confirm the cert appears under Personal → Certificates

## Installing Windows Admin Center

1. Download and run the WAC installer → select **Express setup**
2. Generate a self-signed cert, disable updates
3. Log in with an `-adm` account
4. Add domain hosts
5. Install **Active Directory** and **DNS** extensions
6. Uninstall **Azure** and **Cluster** extensions