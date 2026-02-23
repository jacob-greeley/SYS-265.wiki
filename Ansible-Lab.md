# SYS-265 Automation with Ansible Lab

> ***

## Overview

This lab extends Linux automation from SYS-255 to include advanced Ansible topics across a heterogeneous environment including Ubuntu, Rocky Linux, and Windows hosts. Ansible is installed on an Ubuntu controller node and used to manage two Rocky Linux servers and two Windows machines via SSH.

**Lab Architecture:**

| Machine | IP | OS | Role |
|--------------------|-------------------|---------------------|--------------------------------------|
| fw01-jacob         | 10.0.5.2          | pfSense             | Firewall/Gateway                     |
| ad01-jacob         | 10.0.5.5          | Windows Server Core | Domain Controller / DNS              |
| mgmt01-jacob       | 10.0.5.10         | Windows Server 2022 | Management / Ansible Windows Target  |
| wks01-jacob        | 10.0.5.154 (DHCP) | Windows 11          | Workstation / Ansible Windows Target |
| controller01-jacob | 10.0.5.90         | Ubuntu              | Ansible Controller                   |
| ansible01-jacob    | 10.0.5.91         | Rocky Linux         | Ansible Managed Node                 |
| ansible02-jacob    | 10.0.5.92         | Rocky Linux         | Ansible Managed Node (Webmin)        |

***

## Steps In Order

### Part 1: Controller Setup (Ubuntu — controller01-jacob)

#### Network Configuration
```bash
# Check interface name
ip a

# Edit netplan config
sudo vim /etc/netplan/50-cloud-init.yaml
```

Netplan file content:
```yaml
network:
  ethernets:
    ens18:
      addresses: [10.0.5.90/24]
      nameservers:
        addresses: [10.0.5.5]
        search: [jacob.local]
      routes:
        - to: default
          via: 10.0.5.2
  version: 2
```

```bash
# Apply config
sudo netplan apply

# Set hostname
sudo hostnamectl set-hostname controller01-jacob
```

#### Create User Accounts
```bash
# Create named sudo user
sudo adduser jacob
sudo usermod -aG sudo jacob

# Create deployer user
sudo adduser deployer
# Enter password when prompted
sudo usermod -aG sudo deployer
```

#### Configure Passwordless Sudo for Deployer
```bash
sudo nano /etc/sudoers.d/sys265
```
Add:
```
deployer    ALL=(ALL)    NOPASSWD: ALL
```

#### Install Ansible
```bash
sudo apt install ansible sshpass python3-paramiko -y

# Verify installation
ansible --version
```

#### Install Windows Ansible Collection
```bash
ansible-galaxy collection install ansible.windows
```

***

### Part 2: Managed Node Setup (Rocky Linux — ansible01-jacob and ansible02-jacob)

> Run on both nodes, adjusting IP and hostname accordingly.

#### Network Configuration
```bash
# Check interface name
ip a

# ansible01-jacob
sudo nmcli con mod ens18 ipv4.addresses 10.0.5.91/24
sudo nmcli con mod ens18 ipv4.gateway 10.0.5.2
sudo nmcli con mod ens18 ipv4.dns 10.0.5.5
sudo nmcli con mod ens18 ipv4.method manual
sudo nmcli con up ens18

# ansible02-jacob (same but different IP)
sudo nmcli con mod ens18 ipv4.addresses 10.0.5.92/24
sudo nmcli con mod ens18 ipv4.gateway 10.0.5.2
sudo nmcli con mod ens18 ipv4.dns 10.0.5.5
sudo nmcli con mod ens18 ipv4.method manual
sudo nmcli con up ens18
```

#### Set Hostnames
```bash
# On ansible01
sudo hostnamectl set-hostname ansible01-jacob

# On ansible02
sudo hostnamectl set-hostname ansible02-jacob
```

#### Create Deployer User
```bash
sudo useradd -m -G wheel deployer
sudo passwd deployer
# Enter password when prompted
```

#### Configure Passwordless Sudo
```bash
sudo nano /etc/sudoers.d/sys265
```
Add:
```
deployer    ALL=(ALL)    NOPASSWD: ALL
```

***

### Part 3: SSH Key Setup (on controller01-jacob as deployer)

```bash
# Switch to deployer
sudo su - deployer

# Start ssh-agent
eval $(ssh-agent)

# Generate RSA keypair (set a passphrase when prompted)
ssh-keygen -t rsa

# Add key to agent for 4 hours
ssh-add -t 14400 ~/.ssh/id_rsa

# Copy public key to managed nodes
ssh-copy-id deployer@ansible01-jacob
ssh-copy-id deployer@ansible02-jacob

# Test passwordless SSH
ssh deployer@ansible01-jacob
ssh deployer@ansible02-jacob
```

> **Note:** You will need to re-run `eval $(ssh-agent)` and `ssh-add -t 14400 ~/.ssh/id_rsa` at the start of each session as the key expires after 4 hours.

***

### Part 4: Ansible Directory Structure and Inventory

```bash
# As deployer on controller01-jacob
mkdir -p ~/ansible/roles
cd ~/ansible

# Create inventory file
nano inventory.txt
```

Inventory file content:
```
ansible01-jacob
[webmin]
ansible02-jacob

[windows]
mgmt01-jacob
wks01-jacob
[windows:vars]
ansible_shell_type=powershell
ansible_shell_executable=None
```

```bash
# Create ansible.cfg
nano ~/ansible/ansible.cfg
```
```
[defaults]
host_key_checking = false
```

#### First Run - Test Ping
```bash
# Ping all Linux hosts
ansible all -m ping -i inventory.txt

# Run ad-hoc commands
ansible all -a "hostname" -i inventory.txt
ansible all -a "df -h" -i inventory.txt
ansible all -a "uptime" -i inventory.txt
ansible all -a "free -m" -i inventory.txt

# Ping only webmin group
ansible webmin -m ping -i inventory.txt
```

***

### Part 5: Windows Host Preparation (mgmt01-jacob and wks01-jacob)

> Run on both Windows machines in a **64-bit Administrator PowerShell** (not x86).

#### Install and Start OpenSSH Server
```powershell
# Install OpenSSH Server
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

# Start and enable sshd
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'

# Verify
Get-Service sshd
```

#### Set PowerShell as Default SSH Shell

> **Important:** Must be run in 64-bit PowerShell as Administrator, NOT the x86 version.

```powershell
# Set registry key (must use 64-bit PowerShell)
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

# Create OpenSSH registry key if it doesn't exist
New-Item -Path "HKLM:\SOFTWARE\OpenSSH" -Force

# Set PowerShell as default shell
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force

# Also set it in sshd_config for reliability
Stop-Service sshd

# Remove any existing DefaultShell line and add it correctly before Match Group block
(Get-Content C:\ProgramData\ssh\sshd_config) | Where-Object { $_ -notmatch "DefaultShell" } | Set-Content C:\ProgramData\ssh\sshd_config

$content = Get-Content C:\ProgramData\ssh\sshd_config
$matchIndex = ($content | Select-String "Match Group administrators").LineNumber - 1
$newContent = $content[0..($matchIndex-1)] + "DefaultShell C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" + "" + $content[$matchIndex..($content.Length-1)]
$newContent | Set-Content C:\ProgramData\ssh\sshd_config

# Verify config
Get-Content C:\ProgramData\ssh\sshd_config | Select-String -Pattern "DefaultShell|Match Group"

# Restart sshd
Start-Service sshd
Get-Service sshd
```

#### Test Windows Ping from Controller
```bash
# On controller01-jacob
ansible windows -i inventory.txt -m ansible.windows.win_ping -u jacob.greeley-adm@jacob.local --ask-pass
```

***

### Part 6: Webmin Playbook (ansible02-jacob)

> The original semuadmin.webmin Galaxy role is deprecated. This is a custom replacement playbook.

```bash
nano ~/ansible/roles/webmin.yml
```

Playbook content — [webmin.yml](roles/webmin.yml)

```bash
# Run the playbook
ansible-playbook -i inventory.txt roles/webmin.yml
```

Access Webmin at `https://ansible02-jacob:10000` from mgmt01 browser, login as root.

***

### Part 7: Apache Playbook (ansible01-jacob)

```bash
nano ~/ansible/roles/apache.yml
```

Playbook content — [apache.yml](roles/apache.yml)

```bash
# Run the playbook
ansible-playbook -i inventory.txt roles/apache.yml
```

Verify by browsing to `http://ansible01-jacob` from mgmt01.

***

### Part 8: Windows Software Deployment via Chocolatey

```bash
nano ~/ansible/roles/windows_software.yml
```

Playbook content — [windows_software.yml](roles/windows_software.yml)

```bash
# Run the playbook
ansible-playbook -i inventory.txt roles/windows_software.yml -u jacob.greeley-adm@jacob.local --ask-pass
```

Verify installed packages on mgmt01:
```powershell
choco list
```

***

## Ansible Configuration Files

### inventory.txt
```
ansible01-jacob
[webmin]
ansible02-jacob

[windows]
mgmt01-jacob
wks01-jacob
[windows:vars]
ansible_shell_type=powershell
ansible_shell_executable=None
```

### ansible.cfg
```
[defaults]
host_key_checking = false
```

### roles/webmin.yml
```yaml
---
- name: webmin SYS265
  hosts: webmin
  become: true

  tasks:
    - name: Add webmin repository
      yum_repository:
        name: webmin
        description: Webmin Repository
        baseurl: https://download.webmin.com/download/yum
        gpgkey: https://download.webmin.com/jcameron-key.asc
        gpgcheck: yes
        enabled: yes

    - name: Install webmin
      dnf:
        name: webmin
        state: present

    - name: Start and enable webmin service
      systemd:
        name: webmin
        state: started
        enabled: true

    - name: Open port 10000 in firewalld
      firewalld:
        port: 10000/tcp
        permanent: true
        state: enabled
        immediate: true
```

### roles/apache.yml
```yaml
---
- name: Install Apache on ansible01
  hosts: ansible01-jacob
  become: true

  tasks:
    - name: Install httpd
      dnf:
        name: httpd
        state: present

    - name: Start and enable httpd
      systemd:
        name: httpd
        state: started
        enabled: true

    - name: Open port 80 in firewalld
      firewalld:
        port: 80/tcp
        permanent: true
        state: enabled
        immediate: true

    - name: Create index.html
      copy:
        content: "<h1>Hello from ansible01-jacob!</h1>"
        dest: /var/www/html/index.html
```

### roles/windows_software.yml
```yaml
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox, 7zip and Notepad++
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```

***

## Things I Did Not Know

1. **gateway4 is deprecated in newer Ubuntu netplan** — use `routes: - to: default via:` syntax instead

2. **ssh-agent and ssh-add** — the agent holds your decrypted private key in memory so you only enter your passphrase once per session. The `-t 14400` flag sets a 4 hour lifetime for security

3. **NOPASSWD in sudoers** — this doesn't remove the account password, it just allows sudo commands to run without prompting. Required so Ansible doesn't hang waiting for input mid-playbook

4. **Ansible ping module uses SSH not ICMP** — confirmed via tcpdump capture showing TCP port 22 traffic, not ICMP packets

5. **semuadmin.webmin Galaxy role is deprecated** — had to write a custom playbook instead. The lab hints at this possibility

6. **Windows Server 2022 OpenSSH registry key** — `HKLM:\SOFTWARE\OpenSSH` does not get created automatically even when OpenSSH is installed. Must create it manually with `New-Item -Force`

7. **Must use 64-bit PowerShell for system changes** — the x86 version lacks permissions to write certain registry keys. Title bar should say `Administrator: Windows PowerShell` without `(x86)`

8. **DefaultShell in sshd_config must be before Match blocks** — placing it inside or after a `Match Group` block causes sshd to fail to start

9. **Chocolatey v2.0+ removed --local-only flag** — use `choco list` instead of `choco list --local-only`

10. **ansible.windows collection required for newer Ansible** — in Ansible 2.16+ use `ansible.windows.win_ping` instead of just `win_ping`

***

## Links Used

- [Ansible Documentation](https://docs.ansible.com)
- [Ansible Galaxy](https://galaxy.ansible.com)
- [Webmin Download](https://www.webmin.com/download.html)
- [Win32-OpenSSH GitHub](https://github.com/PowerShell/Win32-OpenSSH)
- [Chocolatey Package Search](https://community.chocolatey.org/packages)
- [ansible.windows Collection](https://docs.ansible.com/ansible/latest/collections/ansible/windows/index.html)
