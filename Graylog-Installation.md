Ben Dalton  
1/30/2022

# GRAYLOG Installation notes:

## Prerequisites:  
Syslog  
MongoDB  
Elasticsearch  
Graylog  

## Notes<br/> 
* Spelling is key, particularly when using long strings of code such as the hash code used for accessing the Graylog GUI  
* Make sure to reload each server effected by changes during the process, considering there are 2 other services   
on one machine that need to be reset  
* When editing the configuration file, its a good idea to take a screenshot of the file prior to changes, so any<br/> change can be easily referenced and reversed
* Some changes need a moment to take effect, not being able to access the web GUI for Graylog after reseting is normal
* https://docs.graylog.org/v1/docs/syslog <-**THE HOLY GRAIL**
* The first login requiring a password does not mean the entire SHA256 string placed in the .conf file  
*Make sure to run the SE-Linux commands at the bottom of the graydocs documentation  


## Important Commands
* sudo systemctl daemon-reload  
* sudo systemctl enable (service name)  
* sudo systemctl start (service name)
* curl (IP address:port)  
**The Curl command was critical in the first hour of installation to ensure that the host of the server was healthy and to diagnose networking issues or naming problems.**
* 

## Reflection:  
This installation took a fair amount of time only due to my carelessness in approaching what would be an otherwise fairly standard stack. The installation guide provided by graylog docs covered 99 percent of the installation process.  The morale of this installation was measure twice, cut once.  I started taking notes on a separate piece of paper which detailed each change I had made since it became hard to know what I might need to return to factory new. 