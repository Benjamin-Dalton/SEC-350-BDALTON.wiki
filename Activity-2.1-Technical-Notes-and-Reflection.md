Ben Dalton  
SEC-335  
Spring 2022  
  
# Technical Notes</br>  
* ping uses no ports, but fping and nmap both do  
> nmap can be identified by the three way handshake as opposed to a 2 packet exchange
* Ports that are much larger than normal(normal being 80,443,22,23,20,etc) are called Ephemeral Ports
* the option -sn for nmap is used to scan for ip addresses, and can be seen in action within Activity 2.1, Deliverable 4
* Commands run for Deliverables 8:
> nmap -sn 10.0.5.20-50 |grep 'report for'|awk '{print $5}' |tee sweep3.txt  
> Here we can see the sn option in use, where the last octet of address is used to search between a range  
* When using fping, the options -a and -g allow for the search to do two things:
> -a == show alive  
> -g == generate a target list(this can be done for a whole octet or a range)  
* see https://fping.org/fping.1.html for more on fping  

# Reflections on Activity
* Ping is a useful command, but nmap has much more capability.  Use the command in Technical notes in the future(modify it of course) 
> nmap -sn 10.0.5.20-50 |grep 'report for'|awk '{print $5}' |tee sweep3.txt  
* Remember to use bash commands and make bash scripts for bigger tasks.  I know we have trouble coding one line executable commands, and the bash script we made in group worked really well  
* Remember that NMap works differently depending on the level of privledge an account has, so use sudo when in doubt