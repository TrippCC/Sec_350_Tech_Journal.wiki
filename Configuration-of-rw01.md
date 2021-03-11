## Configuration of rw01
First step is to make sure the network adapter is set to the WAN

next use the default credential to login: champuser/Ch@mpl@1n!21

### Find the terminal and create a user for yourself:

adduser mason

use ENTER to give the default values when asked the given questions.

use "usermod -aG sudo mason" to put your user in the sudo group

### Configuring Hostname

hostnamectl set-hostname rw01-mason

reboot

### Configuring Network Connectivity:

click on the icon in the upper left corner and find advanced network configurations

create a new one and got to "IPv4 settings" give it the correct IP address, netmask, gateway, and DNS addresses.

make sure to save

then go to the web browser and search at your leisure.

### Accessing httpd on web01

go the advanced network configuration

go to the connection name > IPv4 settings > routes

add a new route:

Address: 172.16.50.0

Netmask: 255.255.255.248

Gateway: 10.0.17.1xx (the last 2 numbers of the IP address of the connection on rw01)

restart the network by disconnecting and reconnecting, using http://IP_of_web_server

you should be able to access the test page.

### Splunk
accessing Splunk:

172.16.50.5:8000

Adding data to Splunk:

Settings → Data Inputs → Files and Directories → New Local File and Directory

file or directory: /var/log/remote-syslog

Make sure you: 

Select a source type of of Operating System->linux_messages_syslog

Select segment 4 of the log path to be the host name example:  /var/log/remote-syslog/hostname.

Create a new index called remote-syslog

### Searching on Splunk

Apps > Search and Reporting

Search: index="remote-syslog" process=sshd "fw1-mason" OR "web01-mason"
