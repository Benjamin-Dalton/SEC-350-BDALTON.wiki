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