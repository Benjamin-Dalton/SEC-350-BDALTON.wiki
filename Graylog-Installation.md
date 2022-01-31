Ben Dalton  
1/30/2022

# GRAYLOG Installation notes:

## Prerequisites:  
Syslog  
MongoDB  
Elasticsearch  
Graylog  

## Notes<br/> 
-Spelling is key, particularly when using long strings of code such as the hash code used for accessing the Graylog GUI  
-Make sure to reload each server effected by changes during the process, considering there are 2 other services   
on one machine that need to be reset  
-

## Important Commands
-sudo systemctl daemon-reload  
-sudo systemctl enable (service name)  
-sudo systemctl start (service name)  

## Reflection:  
This installation took a fair amount of time only due to my carelessness in approaching what would be an otherwise fairly standard stack.  