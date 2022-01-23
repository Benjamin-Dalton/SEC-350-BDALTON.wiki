Ben Dalton 1/23/2022 SEC-350<br/>

Notes:<br/>
-when making changes, please refer to the Important commands<br/>
-if current ports need to be checked for status, use firewall-cmd --list-all<br/>
-Go to /etc/rsyslog.conf for modifications to messages and ports for logging<br/>
-within sec350.conf at /etc/rsyslog.d/sec350.conf for details on client<br/>
user=syslog facility<br/>
notice=syslog priority<br/>
@=UDP, @@ means TCP, so we are only going to send UDP<br/>
172.16.50.5=Remote Syslog Server<br/>
-The client is Log01 and the server is Web01

<br/>
IMPORTANT COMMANDS:
logger -t test <WHATEVER><br/>
sudo systemctl restart rsyslog<br/>
sudo tail /var/log/messages<br/>