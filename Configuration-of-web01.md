## Configuration of web01

make sure you have your network adapter on DMZ

### Setting Hostname and Configuring IP address settings

use the command "nmtui" to bring you to the configuration page.

you should know how to do this from here just make sure you are using the right addresses.
### Adding port to web01 firewall
firewall-cmd--add-port=port_number/protocal --permanent
firewall-cmd --reload
firewall-cmd --list-all





