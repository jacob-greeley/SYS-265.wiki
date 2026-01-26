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

What is SNMP? Like I kinda know but not really

It transmits management data between network devices on the application layer and is a protocol. its mainly used to maintain constant uptime and high bandwidth network operations. There's 5 main components, 1. SNMP manager (JKS), running on a central network host queries agents and receives responses for monitoring and configuration, 2 Managed devices devices like routers, switches, and printers contain SNMP agents that expose device status and metrics, 3. SNMP agents software on each device, collects local data and responds to manager requests with operational information, 4. TH Management Information Base (MIB) is a standardized database defining all available data objects, shared between agent and manager, 5, Object Identifiers (OIDs) uniquely address specific metrics in the MIB using hierarchical paths with scalar OIDs for single values and tabular OIDs for grouped data in tables

What different kinds of SNMP traps are there?
Generic traps:
six standard traps:  coldStart, warmStart, linkDown, linkUP, authenticationFailure, and egpNeighborLoss

enterprise traps: custom traps definded to send information about various objects in a managed device, usually manufacturers or IT vendors define enterprise specific traps to enable information  sending about specific objects in their devices.

Is there something Like SNMP that does the same thing but could be more secure?

I found a few different options:

Streaming Telemetry (gNMI, NETCONF, OpenCongfig): Cisco/Juniper push real time data

These repalce SNMP polling model with devices pushing real time data to collectors providing sub second updates and massive scalability.

Prometheus: Open source metrics collections
Open sources time series metric platform that pulls HTTP data from exporters rather than using SNMP directly.

Netflow/sFlow/IPFIX: Flow analysis

Netflow, sFlow, and IPFIX provide flow level visibility into network conversations rather than SNMP's device statistics.

*** 

## Links Used

[SNMP](https://www.fortinet.com/resources/cyberglossary/simple-network-management-protocol#:~:text=Simple%20Network%20Management%20Protocol%20(SNMP)%20is%20an%20application%2Dlayer,(TCP%2FIP)%20family.)
[SNMP traps](https://www.solarwinds.com/resources/it-glossary/snmp-traps)
[Alternatives to SNMP](https://www.quora.com/Are-there-any-alternatives-to-SNMP)