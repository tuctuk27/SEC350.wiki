# Lab 1.1 Routing and DMZ

## rw01
1. Login to vcenter02.cyber.local from VMWare
1. Make sure network adapter 1 is SEC350-WAN

### Terminal Codes
1. passwd
1. sudo adduser tucker
1. Just spam enter
1. sudo usermod -aG sudo tucker
1. sudo hostnamectl set-hostname rw01-tucker
1. ip a

### Add network
1. Network Icon -> Edit Connections -> Wired connection 1 -> IPv3 Settings
1. Set Method to Manual
1. Add Address (Address: 10.0.17.28 | Netmask: 24 | Gateway 10.0.17.2)
1. DNS Servers: 10.0.17.2

***

## fw01
1. Add two more networks - eth1: DMZ | eth2: LAN

## Terminal
1. configure
1. set system host-name fw1-tucker
1. commit -> save
1. exit

1. 
