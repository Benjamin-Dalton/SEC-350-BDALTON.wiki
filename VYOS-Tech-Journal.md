Ben Dalton
1/23/2022
SEC-350

Notes:
-when making changes, please refer to the Important commands<br/>
-In the event of the interface being produced incorrectly, the interface can be deleted using the following command:<br/>
          +delete interfaces ethernet <interface name> address <address><br/>
-If deleted the interfaces can be set in place again using the command: set interfaces ethernet ethX address (IPADDRESS/MASK)<br/>
          +This still requires configure to be active<br/>
-Make sure that the netmask matches the assignment, This caused multiple problems during completion<br/>
-DNS forwarding can be made using set and has three commands that have been used<br/>
+listen-address<br/>
+allow-from<br/>
+system<br/>
-<br/>
<br/>
IMPORTANT COMMANDS:<br/>
Configure<br/>
Commit<br/>
Exit<br/>
Show Interfaces<br/>
Set(see notes for variations)<br/>
