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

# traveler02

## Description
A WAN based road warrior user running Windows 10. (this replaces the linux rw01)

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

***

# nginx01

## Description
A DMZ based nginx web server running Ubuntu (this replaces web01 and apache)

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