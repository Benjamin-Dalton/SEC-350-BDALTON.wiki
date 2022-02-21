### IN order

1. set system hostname fw01-BDalton  
2. set system name server 10.0.17.2  
3. set interfaces ethernet eth0 address 10.0.17.114/24  
4. set interfaces ethernet eth0 description 'BDalton-WAN'  
5. set interfaces ethernet eth1 address 172.16.50.2/29  
6. set interfaces ethernet eth1 description BDalton-DMZ  
7. set interfaces ethernet eth2 address 172.16.150.2  
8. set interfaces ethernet eth2 description 'BDalton-LAN'  
9. set service ssh listen-address 10.0.17.114  
10. set protocols static route 0.0.0.0/0 next-hop 10.0.17.2  
> VERY IMPORTANT, also make sure to commit every 10 commands
11. set service dns forwarding allow-from 172.16.50.0/29
12. set service dns forwarding allow-from 172.16.50.0/29
13. set service dns forwarding listen-address 172.16.50.2
14. set service dns forwarding listen-address 172.16.150.2
15. set service dns forwarding system
16. set nat source rule 10 description "Nat from DMZ to WAN"
17. set nat source rule 10 outbound-interface eth0
18. set nat source rule 10 source address 172.16.50.0/29
19. set nat source rule 10 translation address masquerade
> commit
20. set nat source rule 15 description
21. set nat source rule 15 outbound-interface eth0
22. set nat source rule 15 source address 172.16.150.0/24
23. set nat source rule 15 translation address masquerade
24. set nat source rule 20 description
25. set nat source rule 20 outbound-interface 'eth0'
26. set nat source rule 20 source address 172.16.200.0/28  
set nat source rule 20 translation address masquerade
27. set protocols rip interface eth2
28. set protocols rip network 172.16.50.0/29
29. set nat destination rule 10 desc
30. set nat destination rule 10 destination port 80
31. set nat destination rule 10 inbound-interface eth0
32. set nat destination rule 10 protocol tcp
33. set nat destination rule 10 translation address 172.16.50.3
34. set nat destination rule 10 translation port 80
35. set zone-policy zone WAN interface eth0
36. set zone-policy zone DMZ interface eth1
37. set zone-policy zone LAN interface eth2
38. set firewall name WAN-to-DMZ default-action drop
39. set firewall name WAN-to-DMZ enable-default-log
40. set firewall name WAN-to-DMZ rule 1 action accept
41. set firewall name WAN-to-DMZ rule 1 state established enable(Good to here)
42. set firewall name WAN-to-DMZ rule 10 action accept
43. set firewall name WAN-to-DMZ rule 10 desc
44. set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
45. set firewall name WAN-to-DMZ rule 10 destination port 80
46. set firewall name WAN-to-DMZ rule 10 protocol tcp(Good to Here)
47. set firewall name DMZ-to-WAN default-action drop
48. set firewall name DMZ-to-WAN enable-default-log
49. set firewall name DMZ-to-WAN rule 1 action accept
50. set firewall name DMZ-to-WAN rule 1 state established enable
51. set firewall name DMZ-to-WAN rule 10 action accept
52. set firewall name DMZ-to-WAN rule 10 destination port 123
53. set firewall name DMZ-to-WAN rule 10 protocol udp
54. set firewall name DMZ-to-LAN default-action drop(Good to here)
55. set firewall name DMZ-to-LAN enable-default-log
56. set firewall name DMZ-to-LAN rule 1 action accept
57. set firewall name DMZ-to-LAN rule 1 state established enable
58. set firewall name DMZ-to-LAN rule 10 action accept
59. set firewall name DMZ-to-LAN rule 10 destination port 1514
60. set firewall name DMZ-to-LAN rule 10 protocol udp
61. set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
62. set firewall name LAN-to-DMZ default-action drop
63. set firewall name LAN-to-DMZ enable-default-log(Good to here)
64. set firewall name LAN-to-DMZ rule 10 action accept
65. set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
66. set firewall name LAN-to-DMZ rule 10 destination port 80
67. set firewall name LAN-to-DMZ rule 10 protocol tcp
68. set firewall name LAN-to-DMZ rule 20 action accept
69. set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.0/29
70. set firewall name LAN-to-DMZ rule 20 destination port 22
71. set firewall name LAN-to-DMZ rule 20 protocol tcp
72. set firewall name LAN-to-DMZ rule 20 source address 172.16.200.11
73. set firewall name LAN-to-WAN default-action drop
74. set firewall name LAN-to-WAN enable-default-log
75. set firewall name LAN-to-WAN rule 1 action accept
76. set firewall name WAN-to-LAN default-action drop
77. set firewall name WAN-to-LAN enable-default-log
78. set firewall name WAN-to-LAN rule 1 action accept
79. set firewall name WAN-to-LAN state established enable
80. set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
81. set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
82. set zone-policy zone LAN from DMZ firewall name DMZ-TO-LAN
83. set zone-policy zone LAN from WAN firewall name WAN-to-LAN
84. set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
85. set zone-policy zone WAN from LAN firewall name LAN-to-WAN
86. set system syslog host 172.16.200.10 facility kern level debug
87. set system syslog host 172.16.200.10 format octet-counted
88. set system syslog host 172.16.200.10 port 1514
