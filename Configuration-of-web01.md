## Configuration of web01

make sure you have your network adapter on DMZ

### Setting Hostname and Configuring IP address settings

use the command "nmtui" to bring you to the configuration page.

you should know how to do this from here just make sure you are using the right addresses.
### Adding port to web01 firewall

firewall-cmd--add-port=port_number/protocol --permanent

firewall-cmd --reload

firewall-cmd --list-all

### Configuring rsyslog client on web01

cd /etc/rsyslog.d

vi sec350.conf

user.notice @172.16.50.5 (IP address of log01 at this time)

authpriv.*  @172.16.50.5

:wq to exit vi

systemctl restart rsyslog

### Testing rsyslog

note: you have to "tail -f /var/log/messages" on log01 first

sudo systemctl restart rsyslog

logger -t test TESTING

in subsequent tests you just have to restart rsyslog and use something similar to the above command for example:

logger -t SEC350 Testing from Web01 to Log01 with Custom RsysLog Config




