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

#$UDPServerRun 514

#$ModLoad imtcp

#$InputTCPServerRun 514

these will need to be re-commented when you use custom rsyslog config

systemctl restart rsyslog

netstat -tupan | grep 514

### Testing rsyslog

tail -f /var/log/messages 

(look at web01 for rest of instructions)
tail /var/log/messages (use this to see if your test message worked)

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
restart rsyslog

repeat logger test from web01

### Searching for log with parameters
cat /var/log/remote-syslog/web01-mason/2021.02.09.SEC350.log

      ^path of log file     ^remote device   ^date the log was filed

### Showing permissions of log files on remote devices
ls -l /var/log/remote-syslog/web01-mason/

this will bring up a list of the type of logs that are logged.
you can "cat" the type of log and see all similar logs for example:

cat /var/log/remote-syslog/web01-mason/*sshd*.log

this will print out all the log having to do with sshd on web01-mason

### Download and use tree
sudo yum install tree

to see all the logs in tree format:

tree /var/log/remote-syslog/

use the command shown in the previous step to show the login.log file from fw1-mason

cat /var/log/remote-syslog/fw1-mason/*login.log

cd /var/log/remote-syslog

ls to see if all servers are there (fw01,fw-mgmt,web01) if they are not there make sure they are sending their logs to the correct location and restart rsyslog. In addition, you can log out and log in with incorrect credentials to generate logs.

### Splunk
to obtain it use a get from the web server 10.0.17.3:

wget -c HTTP://10.0.17.3/sec350/splunk-8.0.5.rpm

install it:

rpm -ivh splunk-8.0.5.rpm

Start splunk:

cd /opt/splunk/bin

./splunk start --accept-license

(make sure to remember your password)

./splunk enable boot-start

make sure to add 8000/tcp on to the firewall

access the webpage on rw01 by using 172.16.50.5:8000

