Look on fw01 for the general commands

eth0- LAN 172.16.150.3/24

eth1- MGMT 172.16.200.10/28

show interfaces to make sure everything is right

set up gateway and next-hop shown in fw01

you will need to set up the nat source rules for the mgmt network in the same way we did for the 

DMZ and LAN networks (look at nat source rule 10 in fw01 config)

Also see DNS forwarding

Set system hostname 

and set gateway to 172.16.150.2

