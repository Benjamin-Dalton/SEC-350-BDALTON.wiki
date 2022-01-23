Ben Dalton
1/23/2022
SEC-350

Notes:
-when making changes, please refer to the Important commands`\n`
-In the event of the interface being produced incorrectly, the interface can be deleted using the following command:
          +delete interfaces ethernet <interface name> address <address>
-If deleted the interfaces can be set in place again using the command: set interfaces ethernet ethX address (IPADDRESS/MASK)
          +This still requires configure to be active
-Make sure that the netmask matches the assignment, This caused multiple problems during completion
-DNS forwarding can be made using set and has three commands that have been used
+listen-address
+allow-from
+system
-

IMPORTANT COMMANDS:
Configure
Commit
Exit
Show Interfaces
Set(see notes for variations)
