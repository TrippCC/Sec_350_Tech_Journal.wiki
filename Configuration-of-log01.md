## Configuration of log01
see Configuration of web01, it is exactly the same

### Setting up httpd
while elevated as a sudo user: yum install httpd -y
systemctl enable httpd
systemctl start httpd
systemctl status httpd

### Adding ports
See Configuration of web01
### Allowing rsyslog messages over port 514
navigate to /etc/rsyslog.conf

uncomment:
#$ModLoad imudp
#UDPServerRun 514

#$ModLoad imtcp
#$InputTCPServerRun 514

systemctl restart rsyslog

netstat -tupan | grep 514

### Testing rsyslog

tail -f /var/log/messages 

(look at web01 for rest of instructions)


