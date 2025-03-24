![network diagram](https://github.com/user-attachments/assets/6ad7494f-8796-466d-bfce-3acf26e241d6)

# Requirements
* All systems should have an accurate hostname.
* All Linux systems should have a named sudo or administrator user.
* The two new ubuntu systems do not have a host firewall enabled, this is ok (for now)
* wks1, mgmt01 should be able to surf the internet.
* wks1, mgmt01 should be able to navigate to nginx01
* mgmt01 should be able to ssh to nginx01
* nginx01 and dhcp01 should have wazuh agents installed and be able to connect to wazuh
* nginx01 should have a custom web page (practice this on jump)
* traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address.
* traveler should be able to perform ssh keybased authentication with jump.  Traveler is a Windows box, but ssh on powershell is nearly exactly the same as linux to include key generation.  You will need to add a new public key to authorized_keys.
* dhcp01 should serve a pool of dhcp addresses to the LAN from .100 to .150.
* WKS1 should use dhcp addressing

* jump = wazuh!!!!!!!!!!!!!!!!!!!!

# traveler02

## Description
A WAN based road warrior user running Windows 10. (this replaces the linux rw01)

## Default Username & Password
* Username: champuser
* Password: Ch@mpl@1n!22

## Procedure
1. Settings -> About -> Rename this PC -> traveler02-tucker
1. Ethernet properties:
> IP address: 10.0.17.28 | Subnet mask: 255.255.255.0 | Default gateway: 10.0.17.110 | Preferred DNS server: 10.0.17.110

***

# edge02

## Description
A vyOS Firewall with three interfaces (WAN, DMZ, LAN).  You will need to add an interface using vCenter. (this replaces fw01)

## Default Username & Password
* Username: vyos
* Password: Ch@mpl@1n!22

## Procedure
1. Add another network adapter (WAN, DMZ, LAN)
1. `configure`
1. `set system host-name edge02-tucker`
1. `commit` -> `save`
1. `configure`
1. `set system login user tucker`
1. `set system login user tucker authentication plaintext-password tuckerwolfson27`
1. All new users have admin privileges by default
1. `set interfaces ethernet eth0 address '10.0.17.110/24'`
1. `set interfaces ethernet eth0 description 'SEC350-01-WAN'`
1. `set interfaces ethernet eth1 address '172.16.50.2/29'`
1. `set interfaces ethernet eth1 description 'TUCKER-DMZ'`
1. `set interfaces ethernet eth2 address '172.16.150.2/24'`
1. `set interfaces ethernet eth2 description 'TUCKER-LAN'`
1. `set system name-server '10.0.17.128'`
1. `set protocols rip interface eth2`
1. `set protocols rip network '172.16.50.0/29'`
1. `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
1. `set service dns forwarding allow-from '172.16.50.0/29'`
1. `set service dns forwarding allow-from '172.16.150.0/24'`
1. `set service dns forwarding allow-from '172.16.200.0/28'`
1. `set service dns forwarding listen-address '172.16.50.2'`
1. `set service dns forwarding listen-address '172.16.150.2'`
1. `set service dns forwarding system`
1. `set service ssh listen-address '0.0.0.0'`
1. `set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'`
1. `set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'`
1. `set zone-policy zone DMZ interface 'eth1'`
1. `set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'`
1. `set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'`
1. `set zone-policy zone LAN interface 'eth2'`
1. `set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'`
1. `set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'`
1. `set zone-policy zone WAN interface 'eth0'`
1. `set firewall name DMZ-to-LAN default-action 'drop'`
1. `set firewall name DMZ-to-LAN enable-default-log`
1. `set firewall name DMZ-to-LAN rule 1 action 'accept'`
1. `set firewall name DMZ-to-LAN rule 1 state established 'enable'`
1. `set firewall name DMZ-to-LAN rule 10 action 'accept'`
1. `set firewall name DMZ-to-LAN rule 10 description 'wazuh agent communications`
1. `with wazuh server'`
1. `set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'`
1. `set firewall name DMZ-to-LAN rule 10 destination port '1514,1515'`
1. `set firewall name DMZ-to-LAN rule 10 protocol 'tcp'`
1. `set firewall name DMZ-to-WAN default-action 'drop'`
1. `set firewall name DMZ-to-WAN enable-default-log`
1. `set firewall name DMZ-to-WAN rule 1 action 'accept'`
1. `set firewall name DMZ-to-WAN rule 1 state established 'enable'`
1. `set firewall name LAN-to-DMZ default-action 'drop'`
1. `set firewall name LAN-to-DMZ enable-default-log`
1. `set firewall name LAN-to-DMZ rule 1 action 'accept'`
1. `set firewall name LAN-to-DMZ rule 1 state established 'enable'`
1. `set firewall name LAN-to-DMZ rule 10 action 'accept'`
1. `set firewall name LAN-to-DMZ rule 10 description 'Allow LAN http access to`
1. `web01'`
1. `set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'`
1. `set firewall name LAN-to-DMZ rule 10 destination port '80'`
1. `set firewall name LAN-to-DMZ rule 10 protocol 'tcp'`
1. `set firewall name LAN-to-DMZ rule 20 action 'accept'`
1. `set firewall name LAN-to-DMZ rule 20 description 'Allow mgmt01 to ssh into`
1. `DMZ systems'`
1. `set firewall name LAN-to-DMZ rule 20 destination port '22'`
1. `set firewall name LAN-to-DMZ rule 20 protocol 'tcp'`
1. `set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'`
1. `set firewall name LAN-to-WAN default-action 'drop'`
1. `set firewall name LAN-to-WAN enable-default-log`
1. `set firewall name LAN-to-WAN rule 1 action 'accept'`
1. `set firewall name WAN-to-DMZ default-action 'drop'`
1. `set firewall name WAN-to-DMZ enable-default-log`
1. `set firewall name WAN-to-DMZ rule 10 action 'accept'`
1. `set firewall name WAN-to-DMZ rule 10 description 'Allow HTTP from WAN to`
1. `DMZ'`
1. `set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'`
1. `set firewall name WAN-to-DMZ rule 10 destination port '80'`
1. `set firewall name WAN-to-DMZ rule 10 protocol 'tcp'`
1. `set firewall name WAN-to-LAN default-action 'drop'`
1. `set firewall name WAN-to-LAN enable-default-log`
1. `set firewall name WAN-to-LAN rule 1 action 'accept'`
1. `set firewall name WAN-to-LAN rule 1 state established 'enable'`

***

# nginx01

## Description
A DMZ based nginx web server running Ubuntu (this replaces web01 and apache)

## Default Username & Password
* Username: champuser
* Password: Ch@mpl@1n!22

## Procedure
1. Network adapter DMZ in Settings
1. `hostnamectl set-hostname nginx02-tucker`
1. `sudo adduser tucker`
1. `sudo usermod -aG sudo tucker`

***

# dhcp01

## Description
A LAN based dhcp server running Ubuntu

## Default Username & Password
* Username: champuser
* Password: Ch@mpl@1n!22

## Procedure
1. Start by switching adapter to LAN in settings
1. `hostnamectl set-hostname dhcp02-tucker`
1. `sudo adduser tucker`
1. `sudo usermod -aG sudo tucker`

***

# wks01

## Description
Workstation that should be able to connect with each other

***

# mgmt01

## Description
Workstation that should be able to connect with each other

***

# fw-mgmt

## Description
Firewall for management

## Procedure
1. Two network adapters (LAN, MGMT) in Settings
1. `configure`
1. `set system login user tucker`
1. `set system login user tucker authentication plaintext-password tuckerwolfson27`
1. All new users have admin privileges by default
1. `set interfaces ethernet eth0 address '172.16.150.3/24'`
1. `set interfaces ethernet eth0 description 'TUCKER-LAN'`
1. `set interfaces ethernet eth1 address '172.16.200.2/28'`
1. `set interfaces ethernet eth1 description 'TUCKER-MGMT'`
1. `set system host-name 'fw-mgmt-tucker'`
1. `set system name-server '172.16.150.2'`
1. `set protocols rip interface eth0`
1. `set protocols rip network '172.16.200.0/28'`
1. `set protocols static route 0.0.0.0/0 next-hop 172.16.150.2`
1. `set service dns forwarding allow-from '172.16.200.0/28'`
1. `set service dns forwarding listen-address '172.16.200.2'`
1. `set service dns forwarding system`
1. `set service ssh listen-address '0.0.0.0'`
1. `set zone-policy zone LAN from MGMT firewall name 'MGMT-to-LAN'`
1. `set zone-policy zone LAN interface 'eth0'`
1. `set zone-policy zone MGMT from LAN firewall name 'LAN-to-MGMT'`
1. `set zone-policy zone MGMT interface 'eth1'`
1. `set firewall name LAN-to-MGMT default-action 'drop'`
1. `set firewall name LAN-to-MGMT enable-default-log`
1. `set firewall name LAN-to-MGMT rule 1 action 'accept'`
1. `set firewall name LAN-to-MGMT rule 1 state established 'enable'`
1. `set firewall name LAN-to-MGMT rule 10 action 'accept'`
1. `set firewall name LAN-to-MGMT rule 10 description 'wazuh agent traffice to`
1. `wazuh'`
1. `set firewall name LAN-to-MGMT rule 10 destination address '172.16.200.10'`
1. `set firewall name LAN-to-MGMT rule 10 destination port '1514,1515'`
1. `set firewall name LAN-to-MGMT rule 10 protocol 'tcp'`
1. `set firewall name LAN-to-MGMT rule 20 action 'accept'`
1. `set firewall name LAN-to-MGMT rule 20 description 'MGMT01 tls to wazuh'`
1. `set firewall name LAN-to-MGMT rule 20 destination address '172.16.200.10'`
1. `set firewall name LAN-to-MGMT rule 20 destination port '443'`
1. `set firewall name LAN-to-MGMT rule 20 protocol 'tcp'`
1. `set firewall name LAN-to-MGMT rule 30 action 'accept'`
1. `set firewall name LAN-to-MGMT rule 30 description 'MGMT01 ssh to wazuh'`
1. `set firewall name LAN-to-MGMT rule 30 destination address '172.16.200.10'`
1. `set firewall name LAN-to-MGMT rule 30 destination port '22'`
1. `set firewall name LAN-to-MGMT rule 30 protocol 'tcp'`
1. `set firewall name MGMT-to-LAN default-action 'drop'`
1. `set firewall name MGMT-to-LAN description 'MGMT access to LAN'`
1. `set firewall name MGMT-to-LAN enable-default-log`
1. `set firewall name MGMT-to-LAN rule 1 action 'accept'`
1. `set firewall name MGMT-to-LAN rule 1 state established 'enable'`
1. `set firewall name MGMT-to-LAN rule 10 action 'accept'`
1. `set firewall name MGMT-to-LAN rule 10 description 'MGMT access to DMZ'`
1. `set firewall name MGMT-to-LAN rule 10 destination address '172.16.50.0/29'`
1. `set firewall name MGMT-to-LAN rule 20 action 'accept'`
1. `set firewall name MGMT-to-LAN rule 20 description 'MGMT access to LAN'`
1. `set firewall name MGMT-to-LAN rule 20 destination address '172.16.150.0/24'`
