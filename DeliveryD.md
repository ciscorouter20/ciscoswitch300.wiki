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

Show ip route
