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

these will need to be re-commented when you use custom rsyslog config

systemctl restart rsyslog

netstat -tupan | grep 514

### Testing rsyslog

tail -f /var/log/messages 

(look at web01 for rest of instructions)

### Custom Configuration for logs

go to /etc/rsyslog.d and create a new file called 03-sec350.conf and enter this in:

module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
	string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
	action(type="omfile" dynaFile="DynFile")
}

### Searching for log with parameters
cat /var/log/remote-syslog/web01-mason/2021.02.09.SEC350.log
      ^path of log file     ^remote device   ^date the log was filed

### Showing permissions of log files on remote devices
ls -l /var/log/remote-syslog/web01-mason/

this will bring up a list of the type of logs that are logged.
you can "cat" the type of log and see all similar logs for example:

cat /var/log/remote-syslog/web01-mason/*sshd*.log

this will print out all the log having to do with sshd on web01-mason