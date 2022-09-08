DHCP

DHCP pool aanmaken:
Ip dhcp pool kamer12 ( naam )
Network 192.168.50.0 255.255.255.0
Default router 192.168.50.1

Nu aangeven welke adressen niet in de DHCP mogen
Ip dhcp excluded-adress 192.168.50.1 192.168.50.49
Ip dhcp excluded-adress 192.168.50.200 192.168.50.254

RIP
Aangeven welke netwerker de router mag adverteren. Dit zijn alle netwerken die op de router zijn aangesloten:
Router rip
network 10.0.0.0
network 40.0.0.0
network 60.0.0.0 

De routeringstabel opvragen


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


Show ip route
