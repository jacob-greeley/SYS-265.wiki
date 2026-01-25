> ***

## Overview of Lab 2: Network Management


***

## Useful Information to remember

### Commands

Create sudo user:
```
sudo useradd -m -s /bin/bash username
sudo passwd username
sudo usermod -aG wheel username
```
Set hostname:
```
sudo hostnamectl set-hostname web01-jacob
echo "127.0.0.1 web01-jacob" | sudo tee -a /etc/hosts
```

Network Config (Static IP + DNS)

Complete nmcli setup (ens18):
```
sudo nmcli con mod ens18 ipv4.addresses 10.0.5.200/24
sudo nmcli con mod ens18 ipv4.gateway 10.0.5.2
sudo nmcli con mod ens18 ipv4.dns "10.0.5.5"
sudo nmcli con mod ens18 ipv4.dns-search "jacob.local"
sudo nmcli con mod ens18 ipv4.method manual
sudo nmcli con mod ens18 connection.autoconnect yes
sudo nmcli con down ens18 && sudo nmcli con up ens18
```


Disable root SSH:
```
sudo nano /etc/ssh/sshd_config
PermitRootLogin no
sudo systemctl restart sshd
```

SSH command:
```
ssh jacob@server-ip or server name
```

SNMP Server Setup (web01)

Backup default config:
```
sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.backup
sudo truncate -s 0 /etc/snmp/snmpd.conf
```

Basic config:
```
sudo vi /etc/smnp/snmpd.conf

com2sec myNetwork 10.0.5.0/24 SYS265
group myROGroup v2c myNetwork
view all include .1 80
access myROGroup "" any noauth exact all none none
```

Enable service:
```
sudo systemctl enable snmpd --now
sudo firewall-cmd --permanent --add-port=161/udp
sudo firewall-cmd --reload
```

SNMP Client Testing (nmon01)

Install tools:
```
sudo dnf install -y net-snmp-utils iputils
```

Windows RDP (MGM01/AD01)

Enable RDP (PowerShell on target):
```
Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name "fDenyTSConnections" -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

tcpdump SNMP Capture (web01)

Install:
```
sudo dnf install tcpdump -y
```
Capture SNMP:
```
sudo tcpdump -i ens18 -s0 -A -c 10 port 161
```

Lab Network Map

nmon01: 10.0.5.200 (monitoring)
web01: 10.0.5.200 (web)
fw01/ad01: 10.0.5.2 (firewall/AD)
dns: 10.0.5.5
gateway: 10.0.5.2




***

## Things I did not know 



*** 

## Links Used