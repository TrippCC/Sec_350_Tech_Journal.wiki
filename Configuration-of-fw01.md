## Configuration of fw01

make sure you have 3 network adapters and they are connected in this order 
1: WAN
2: DMZ
3: LAN

log in to fw01 using the default vyos credentials: vyos/Ch@mpl@1n!21

### Configuring the hostname of fw01
this is where the process of using "configure", statement, "commit", "save", "exit" is essential

setting hostname:

configure

set system host-name fw1-yourname

commit

save

exit 


### Configuring the network adapters on fw01

use the "show interfaces" command to show you all the interface on the system

eth0 might be setup to use dhcp, if so use:

configure 

delete interfaces ethernet eth0 address dhcp

set interfaces ethernet eth0 address 10.0.17.x/24

commit

save

exit

use the set command above to set the other interfaces

another helpful command is:

set interfaces ethernet eth0 description "Insert description of interface here"

when you use "show interfaces" again your description should show.

finally you must set the gateway:

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set system name [TAB]

set system name-server 10.0.17.2

commit

save

exit

### Configuring fw01 for NAT and DMZ Forwarding on fw01:

configure

set nat source rule 10 description “NAT FROM DMZ to WAN”

set nat source rule 10 outbound-interface eth0

set nat source rule 10 source address 172.16.50.0/29

set nat source rule 10 translation address masquerade

commit

save

show nat source rule 10 

set service dns forwarding listen-address address_of_DMZ_Adapter_on_fw01

set service dns forwarding allow-from address_of_DMZ_network/netmask

commit 

save

(You will also need to do this for LAN to WAN)
### Send logs to log01

set system syslog host <IP_of_Log01> facility authpriv level info

commit

save

exit

exit

log in again and put wrong password to see if logs have shown up

### Enable SSH login on fw01

set service ssh listen-address 10.0.17.144

commit

save

###Setting static routes

set protocols static route 172.16.200.0/28 next-hop 172.16.150.3

(this should all web to ping the "new" log location)

### Creating Zone Policies

set zone-policy zone WAN interface eth0

set zone-policy zone DMZ interface eth1

set zone-policy zone LAN interface eth2

### Setting up firewalls between zones

set firewall name WAN-to-DMZ default-action drop

set firewall name WAN-to-DMZ enable-default-log

set firewall name DMZ-to-WAN default-action drop

set firewall name DMZ-to-WAN enable-default-log

set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ

set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN

### setting up rules on firewalls

set firewall name WAN-to-DMZ rule 10 action accept

set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3

set firewall name WAN-to-DMZ rule 10 destination port 80

set firewall name WAN-to-DMZ rule 10 protocol tcp

set firewall name WAN-to-DMZ rule 10 description "Allow Wan Access to Web01 HTTP"

Always remember to commit and save

we need to allow authorized connection back out

set firewall name DMZ-to-WAN rule 1 action accept

set firewall name DMZ-to-WAN rule 1 state established enable

commit

save

### DMZ-to-LAN firewall
(repeat "setting up firewalls between zones" for the DMZ-to-LAN firewall

set firewall name DMZ-to-LAN rule 10 action accept

set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10

set firewall name DMZ-to-LAN rule 10 destination port 514

set firewall name DMZ-to-LAN rule 10 protocol udp

commit

save

set firewall name DMZ-to-LAN rule 15 action accept 

set firewall name DMZ-to-LAN rule 15 state established enable

commit

save

### LAN-to-DMZ

(repeat "setting up firewalls between zones" for this firewall)

set firewall name LAN-to-DMZ rule 10 action accept

set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3

set firewall name LAN-to-DMZ rule 10 destination port 80

set firewall name LAN-to-DMZ rule 10 protocol tcp

commit

save

### LAN-to-WAN

(repeat "setting up firewalls between zones" for this firewall)

set firewall name LAN-to-WAN rule 10 action accept

commit

save

### WAN-to-LAN 
(repeat "setting up firewalls between zones" for this firewall)

set firewall name WAN-to-LAN rule 10 action accept 

set firewall name WAN-to-LAN rule 10 state established enable

commit

save



