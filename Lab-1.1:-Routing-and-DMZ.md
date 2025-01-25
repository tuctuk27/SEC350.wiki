# rw01
1. Login to vcenter02.cyber.local from VMWare
1. Make sure network adapter 1 is SEC350-WAN

## Terminal
1. passwd
1. sudo adduser tucker
1. Just spam enter
1. sudo usermod -aG sudo tucker
1. sudo hostnamectl set-hostname rw01-tucker
1. ip a

## Add network
1. Network Icon -> Edit Connections -> Wired connection 1 -> IPv3 Settings
1. Set Method to Manual
1. Add Address (Address: 10.0.17.28 | Netmask: 24 | Gateway 10.0.17.2)
1. DNS Servers: 10.0.17.2

***

# fw01
1. Add two more networks - eth1: DMZ | eth2: LAN

## Terminal
1. configure
1. set system host-name fw1-tucker
1. commit -> save
1. exit

### Give descriptions to each ethernet
1. configure
1. delete interfaces ethernet eth[#] address dhcp - run through each one
1. set interfaces ethernet eth0 description SEC350-WAN
1. set interfaces ethernet eth1 description TUCKER-DMZ
1. set interfaces ethernet eth2 description TUCKER-LAN
1. commit -> save -> exit

### Set IP Addresses
1. configure
1. set interfaces ethernet eth0 address 10.0.17.28/24
1. set interfaces ethernet eth1 address 172.16.50.2/29
1. set interfaces ethernet eth2 address 172.16.150.2/24
1. commit -> save -> exit

### Gateway and DNS
1. configure
1. set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
1. set system name-server 10.0.17.2
1. commit -> save -> exit
1. ping google.com - **RUN AS TEST**

***

# web01

## Terminal
1. nmtui
1. IP Address: 172.16.50.3/29, Gateway/DNS Server: 172.16.50.2
1. If Domain Name not There, go to nmtui and deactivate and activate again for changes to take place

## Go to fw01 terminal
1. configure
1. set nat source rule 10 description "NAT FROM DMZ to WAN"
1. set nat source rule 10 outbound-interface eth0
1. set nat source rule 10 source addresss 172.16.50.0/29
1. set nat source rule 10 translation address masquerade
1. commit -> save
1. configure
1. set service dns forwarding listen-address 172.16.50.2
1. set service dns forwarding allow-from 172.16.50.0/29
1. set service dns forwarding system
1. commit -> save

***

# log01
1. EDIT SETTINGS IN LOG FOR DMZ NETWORK NOT WAN!!!!!!!!!!

## Terminal
1. nmtui
1. IP Address: 172.16.50.5/29 | Gateway/DNS Server: 172.16.50.2

***

# web01

## Terminal
1. yum install httpd - make sure you're on root!!!
1. firewall-cmd --permanent --add-port=80/tcp
1. firewall-cmd --permanent --add port=443/tcp
1. systemctl enable httpd
1. systemctl start httpd
1. systemctl status httpd

## rw01
1. Ethernet -> Edit Connections -> IPv4 Settings -> Routes
1. Address: 172.16.50.0 | Netmask: 255.255.255.248 | Gateway: 10.0.17.128
1. Turn off ethernet, turn on ethernet
1. Go to http://172.16.50.3 - ITS OKAY TO WAIT FOR A BIT!!

***

# Rsyslog on log01

## log01
1. firewall-cmd --zone=public --add-port=514/udp --permanent
1. firewall-cmd --zone=public --add-port=514/tcp --permanent
1. firewall-cmd --reload
1. firewall-cmd --list-all
1. nano /etc/rsyslog.conf
1. Find "Provides UDP syslog reception"
1. Replace text underneath with:
   1. module(load="imudp")
   1. input(type="imudp" port="514")
1. Find "Provides TCP syslog reception"
1. Replace text underneath with:
   1. module(load="imtcp")
   1. input(type="imtcp" port="514")
1. netstat -tupan | grep 514

## web01
1. yum install rsyslog
1. nano /etc/rsyslog.d/sec350.conf
1. type in: user.notice @172.16.50.5
1. system.ctl restart rsyslog

# log01
1. sudo tail /var/log/messages

# web01
1. sudo systemctl restart rsyslog
1. logger -t test TESTFROMWEB01TOLOG01