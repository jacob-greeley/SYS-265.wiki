> ***

## Overview of Lab 1 1: Accessing the AWS Sandbox in Cloud Foundations Course

This lab is a basic set up for future labs ahead of me, there is not a lot new to me other than the AD running on a CLI interface. It consists of setting up WAN and LAN on Pfsense, Window Server 2022 (Desktop and Core), and Windows 11 workstation.

***

## Steps In Order

### Part 1: FW01 - pfSense Configuration

Deploy pfSense VM with two network adapters:

Adapter 1: WAN network
Adapter 2: SYS265-LAN


Configure interfaces (no VLANs):

VMX0/em0 = WAN (assigned public IP, gateway 10.0.17.2)
VMX1/em1 = LAN (10.0.5.2/24)


Disable IPv6 on both interfaces
Disable DHCP on LAN
Verify connectivity: ping google.com from pfSense shell (option 8)

###Part 2: WKS01 - Windows 11 Configuration

First boot: Select "No" for "Connect Now to Save Time Later"
Create local admin account: jacob
Disable all privacy settings
Configure static IP:

IP: 10.0.5.100
Netmask: 255.255.255.0
Gateway: 10.0.5.2
DNS: 10.0.5.2


Set hostname: wks01-jacob
Access pfSense web UI at https://10.0.5.2 (admin/pfsense)
Complete pfSense wizard:

Hostname: fw01-jacob
Domain: jacob.local
Primary DNS: 8.8.8.8
Uncheck "Block RFC1918 Private Networks"


Verify: ping 10.0.5.2 and google.com from WKS01

### Part 3: AD01 - Server Core Domain Controller

Set new administrator password and document it
Configure via sconfig:

IP: 10.0.5.5
Netmask: 255.255.255.0
Gateway: 10.0.5.2
DNS: 10.0.5.2
Hostname: ad01-yourname


Run Windows Update manually
Install AD via PowerShell:

powershellInstall-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "jacob.local"

Reboot and verify domain admin login

### Part 4: MGMT01 - Management Server

Configure network adapter on SYS265-LAN
Set updates to manual via sconfig
Configure static IP:

IP: 10.0.5.10
Gateway: 10.0.5.2
DNS: 10.0.5.5 (AD01)
Hostname: mgmt01-jacob

Join to domain
Install RSAT features:

Active Directory tools
DNS Manager
Group Policy Management


Add AD01 to Server Manager's managed servers

### Part 5: Domain User Configuration

Create domain users via AD Users and Computers:

jacob.greeley (standard user)
jacob.greelet-adm (admin account)


Add -adm account to Domain Admins group

### Part 6: DNS Configuration

Create Reverse Lookup Zone for 10.0.5.0/24 network
Create A record for fw01-jacob → 10.0.5.2
Create PTR records for:

fw01 (10.0.5.2)
ad01 (10.0.5.5)
mgmt01 (10.0.5.10)



### Part 7: Domain Join WKS01

Change WKS01 DNS to point to AD01 (10.0.5.5)
Join WKS01 to the domain




**The Domain is fully Set Up**


***

## Things I did not know/ Want to learn more about

RSTAT tools

RSTAT tools allow IT administrators to remotely manages different roles and features in Windows server from a different computer. You can't install RSAT on computers that are running Home or Standard editions of Windows. You can install it on Professional or Enterprise editions of the WIndows client operation system.

sconfig

this is a command that is used to launch the Server Configuration tools, which is a text based menu driven interface that can be used to manage core settings on a windows server. I kind of figured that that's what it is and used for but I never looked into it and its good to learn about the tools you use instead of just using them.

Pros and cons of using Server Core compared to the GUI for AD

* It is less resource intensive, lightweight and ideally suited for large datacenters and clouds
* Smaller footprint which means smaller attack surface making it less vulnerable than it with desktop
* Harder to learn, less user friendly, it requires a deep knowledge of PowerShell commands and CMD
* Less familiar than just using Desktop

Overall from my research its definitely better to use Server core because it has a smaller atack surface but the trade off is its harder to learn


