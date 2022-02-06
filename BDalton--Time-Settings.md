BDalton  
SEC-350  
Spring 2022  
# Time Settings  
## Notes:  
* Before making conclusions, CEHCK TIMESTAMPS BETWEEN SETUPS.  UTC and EST are 5 hours off, so adjust accordingly for that
* In the event that sec350.conf becomes encrypted:
1. SSH into the affected system from RW01
2. Use VIM to access the affected file, and enter the password
3. Copy file contents into new txt file on RW01
4. SCP file from RW01 to affected server
5. Delete old file and rename new file to sec350.conf
* **Commands Used:**
> sudo cat /var/log/syslog | grep whattimeisit  
> logger -t test whattimeisit  
> Tail /var/log/messages | grep whattimeisit2  
* Time modifications can be reset in sec350.conf
* The specific line that needs to be modified for timestamp configuration is $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
> Make sure to comment or uncomment each section for changes to take effect