Ben Dalton  
SEC-350  
Spring 2022
# Notes https://s3.amazonaws.com/s3-us.vyos.io/rolling/current/vyos-1.4-rolling-202202030910-amd64.iso  
- In the event there are issues, make sure that log01 and wks01 can still contact each other
- Be aware that running the tail command with the find option takes quite a bit of time, at least 3 or 4 mins
- Here are a list of important commands:  
> show firewall name FIREWALL_NAME  
> set firewall name NAME default ...  
> set firewall name NAME default action drop  
> set zone-policy zone NAME from NAME firewall name NAME  
> POWERSHELL: Test-Connection IP_ADDRESS  
> tail /var/log/messages | grep WAN  
- Make sure that each firewall has been re-adjusted for zone changes  

REFLECTION

As of writing this tech journal this lab is incomplete.  I cannot get the log01 to communicate with the other nodes and no information is being sent to graylog as a result.  This was one of the resources that I found handy: https://www.redhat.com/sysadmin/log-aggregation-rsyslog  
  
There is some configuration between the firewalls and systems that is preventing connection, so I am going to delete and restart most of the rules in this lab, since I believe the error is from a firewall rule that is incorrect. Other than that mishap, all installations seem to be in order, and almost every machine can access 172.16.50.3.