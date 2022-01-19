DHCP pool vlan 20
Default router 10.0.0.1
Network 10.0.0.0 255.0.0.0
Exit

Ip dhcp pool vlan 20
Default router 10.0.0.1
Network 10.0.0.0 255.0.0.0
Interface fastethernet 0/2
Switchport acces vlan 20
Interface vlan 20 
Ip address 10.0.0.2 255.0.0.0

