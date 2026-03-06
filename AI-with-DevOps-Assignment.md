# SYS-265 Ansible - AI with DevOps Lab

> ---

## Overview

This lab extended the previous Ansible lab by using AI-generated playbooks to practice system administration, system hardening, and AD DS GPO hardening across a heterogeneous environment. 35 unique elements were generated across 5 groups, and 6 were selected and organized into 3 playbooks (2 elements each). The lab also involved troubleshooting real-world issues including YAML encoding errors, missing inventory flags, SSH not being installed on AD01, and the DefaultShell registry key not being set.

**Lab Architecture:**

| Machine               | IP                | OS                  | Role                                 |
| --------------------- | ----------------- | ------------------- | ------------------------------------ |
| fw01-jacob            | 10.0.5.2          | pfSense             | Firewall/Gateway                     |
| ad01-jacob            | 10.0.5.5          | Windows Server Core | Domain Controller / DNS              |
| mgmt01-jacob          | 10.0.5.10         | Windows Server 2022 | Management / Ansible Windows Target  |
| wks01-jacob           | 10.0.5.154 (DHCP) | Windows 11          | Workstation / Ansible Windows Target |
| controller01-jacob    | 10.0.5.90         | Ubuntu              | Ansible Controller                   |
| ansible01-jacob       | 10.0.5.91         | Rocky Linux         | Ansible Managed Node                 |
| ansible02-jacob       | 10.0.5.92         | Rocky Linux         | Ansible Managed Node                 |

---

## Selected Elements (6 of 35)

| Playbook | Element                              | Category              | Source           |
| ---------| ------------------------------------ | --------------------- | ---------------- |  
| 1        | Expand Windows Event Log Sizes       | System Administration | Group 04, Play 2 |
| 1        | Create Ops User on Rocky Linux       | System Administration | Group 02, Play 1 |
| 2        | SSH Daemon Hardening (Rocky)         | System Hardening      | Group 03, Play 3 |
| 2        | Disable AutoRun / AutoPlay (Windows) | System Hardening      | Group 05, Play 4 |
| 3        | Account Lockout Policy via AD Module | AD DS GPO Hardening   | Group 01, Play 5 |
| 3        | PowerShell Script Block Logging      | AD DS GPO Hardening   | Group 04, Play 5 |

---

## Steps In Order

### Part 1: Re-enable SSH Agent on controller01-jacob

> The SSH key already existed from the previous Ansible lab. The agent just needs to be reloaded each session since it does not persist.

```bash
# Switch to deployer
sudo su - deployer

# Start the agent and load the key (4 hour lifetime)
eval $(ssh-agent)
ssh-add -t 14400 ~/.ssh/id_rsa

# Verify passwordless SSH to Rocky nodes
ssh deployer@ansible01-jacob
ssh deployer@ansible02-jacob
```

---

### Part 2: Update inventory.txt

> The previous lab's inventory was missing the `[rocky]` group, `ad01-jacob` from `[windows]`.
```bash
vi ~/ansible/inventory.txt
```

```ini
[rocky]
ansible01-jacob
ansible02-jacob

[windows]
ad01-jacob
mgmt01-jacob
wks01-jacob

[windows:vars]
ansible_user=jacob.greeley-adm@jacob.local
ansible_shell_type=powershell
ansible_shell_executable=None
```

---

### Part 3: Install and Configure OpenSSH on ad01-jacob

> AD01 was skipped during the original Ansible lab setup. OpenSSH Server had never been installed on it, and the DefaultShell registry key needed to be set so Ansible receives PowerShell instead of cmd.exe.

Run the following on **ad01-jacob's console** in a **64-bit Administrator PowerShell**:

```powershell
# Install OpenSSH Server
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

# Start and enable sshd
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic

# Open port 22 in Windows Firewall
New-NetFirewallRule -DisplayName "OpenSSH Inbound" -Direction Inbound -Protocol TCP -LocalPort 22 -Action Allow

# Create OpenSSH registry key and set PowerShell as default shell
New-Item -Path "HKLM:\SOFTWARE\OpenSSH" -Force
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" `
  -Name DefaultShell `
  -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" `
  -PropertyType String -Force

# Verify sshd is running
Get-Service sshd
```

Verify from controller01-jacob:

```bash
nc -zv ad01-jacob 22
```

---

### Part 4: Run the Playbooks

```bash
# Always specify the inventory file with -i
# Always dry run with --check first
# Use --ask-pass since Windows hosts use password authentication

ansible-playbook -i inventory.txt playbook1_sysadmin.yml --check --ask-pass
ansible-playbook -i inventory.txt playbook1_sysadmin.yml --ask-pass

ansible-playbook -i inventory.txt playbook2_hardening.yml --check --ask-pass
ansible-playbook -i inventory.txt playbook2_hardening.yml --ask-pass

ansible-playbook -i inventory.txt playbook3_gpo.yml --check --ask-pass
ansible-playbook -i inventory.txt playbook3_gpo.yml --ask-pass
```

---

## Playbook Summaries

### playbook1_sysadmin.yml

**Play 1 - Expand Windows Event Log Sizes**

Uses `win_shell` with `wevtutil sl` (set-log) to expand the Security log to 1 GB and System/Application to 500 MB on all Windows hosts. A verification task reads the config back with `wevtutil gl` (get-log) using `changed_when: false`.

**Play 2 - Create Ops User on Rocky Linux**

Creates the `ansibleops` group and user on both Rocky nodes using the `group` and `user` modules. Uses `append: true` when adding the user to `wheel` to avoid replacing existing group memberships. Verifies with the `id` command.

---

### playbook2_hardening.yml

**Play 1 - SSH Daemon Hardening (Rocky)**

Uses `lineinfile` with `regexp` to set four sshd_config directives: `PermitRootLogin no`, `MaxAuthTries 4`, `PermitEmptyPasswords no`, and `ClientAliveInterval 600`. Each task notifies a handler that restarts sshd once at play end. A `sshd -t` syntax check runs before the handler fires to prevent a broken restart.

**Play 2 - Disable AutoRun / AutoPlay (Windows)**

Sets three registry values via `win_regedit`: `NoDriveTypeAutoRun = 255` (0xFF bitmask covering all drive types), `NoAutoplayfornonVolume = 1`, and `DisableAutoplay = 1`. Verifies the primary HKLM value with a `win_shell` read-back task.

---

### playbook3_gpo.yml

**Play 1 - Account Lockout Policy (AD01)**

Targets only `ad01-jacob`. Uses `win_shell` with `Import-Module ActiveDirectory` and `Set-ADDefaultDomainPasswordPolicy` to set lockout threshold to 5 attempts, duration to 30 minutes, and observation window to 15 minutes. Wrapped in `block/rescue` for error handling. Reads back the policy with `Get-ADDefaultDomainPasswordPolicy` to verify.

**Play 2 - PowerShell Script Block Logging (Windows)**

Creates the `ScriptBlockLogging` registry key (which does not exist by default) and sets `EnableScriptBlockLogging = 1` and `EnableScriptBlockInvocationLogging = 1` on all Windows hosts. Logs appear in Event Viewer under Microsoft > Windows > PowerShell > Operational (Event ID 4104).

---

## Ansible Configuration Files

### inventory.txt

```ini
[rocky]
ansible01-jacob
ansible02-jacob

[windows]
ad01-jacob
mgmt01-jacob
wks01-jacob

[windows:vars]
ansible_user=jacob.greeley-adm@jacob.local
ansible_shell_type=powershell
ansible_shell_executable=None
```

### ansible.cfg

```ini
[defaults]
host_key_checking = false
```

---

## Troubleshooting Encountered

### YAML Syntax Error - `did not find expected <document start>`

The playbook files contained Unicode em dash characters (`-`, U+2014) inside comments. Even though they were in comment lines, the YAML parser rejected them. Fixed by replacing all em dashes with plain ASCII hyphens (`-`).

### `[WARNING]: No inventory was parsed` / hosts skipping

Forgot to pass `-i inventory.txt` on the command line. Ansible defaults to implicit localhost when no inventory is specified. Always run with `-i inventory.txt`.

### `[windows:var]` typo in inventory

The Windows group variables section was written as `[windows:var]` instead of `[windows:vars]`. Ansible silently ignored the variables, meaning `ansible_user` and shell settings were never applied.

### ad01-jacob - `sshd` not found

OpenSSH Server was never installed on AD01 during the original lab since it was not in the Windows inventory at the time. Installed manually via `Add-WindowsCapability` on the AD01 console.

### ad01-jacob - `Parameter format not correct - ;\r\n`

Ansible connected successfully via SSH but cmd.exe was being used as the shell instead of PowerShell. The `HKLM:\SOFTWARE\OpenSSH` DefaultShell registry key had not been set. Fixed by creating the key and setting the value to `powershell.exe`, then restarting sshd.

---

## Things I Did Not Know

1. **SSH agent does not persist across sessions** - `eval $(ssh-agent)` and `ssh-add` must be re-run at the start of every new session. The `-t 14400` flag sets a 4 hour lifetime
2. **Unicode characters break YAML parsing** - Even inside comments, non-ASCII characters like em dashes can cause `did not find expected <document start>` errors on Linux systems
3. **`-i inventory.txt` is required every run** - Ansible does not automatically detect an inventory file in the current directory unless `inventory` is set in `ansible.cfg`
4. **`[windows:var]` vs `[windows:vars]`** - Missing the `s` causes all group variables to be silently ignored with no warning
5. **AD01 needs OpenSSH just like any other Windows host** - Being a Domain Controller does not mean SSH is pre-configured. It needs the same OpenSSH setup as mgmt01 and wks01
6. **DefaultShell registry key must be set on every Windows host individually** - It does not get inherited from domain policy or replicated automatically
7. **`append: true` in the user module** - Without this flag, adding a user to a secondary group replaces all their existing groups instead of adding to them
8. **`changed_when: false`** - Marking read-only verification tasks with this keeps Ansible's change count accurate and avoids false positives in the play recap
9. **`ansibleops` vs `deployer`** - In this lab they serve the same purpose. In production, separating the connection account from task-specific accounts limits blast radius if credentials are compromised
10. **`block/rescue` is Ansible's try/catch** - The rescue section only runs if something inside block fails, and provides a clean diagnostic message instead of a raw error dump

---

## Links Used

- [Ansible Documentation](https://docs.ansible.com)
- [ansible.windows Collection](https://docs.ansible.com/ansible/latest/collections/ansible/windows/index.html)
- [Win32-OpenSSH GitHub](https://github.com/PowerShell/Win32-OpenSSH)
- [wevtutil documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil)
- [Set-ADDefaultDomainPasswordPolicy](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-addefaultdomainpasswordpolicy)
- [CIS Benchmark for RHEL/Rocky](https://www.cisecurity.org/benchmark/red_hat_linux)
