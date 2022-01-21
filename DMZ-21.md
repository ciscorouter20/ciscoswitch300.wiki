VPN GRE 

Ip route 0.0.0.0 0.0.0.0 fastethernet 0/1 vooraf

Interface fastethernet 0/1
Ip adress 62.60.60.40 (publieke adres) 255.255.255.0

Interface tunnel 1 
Ip adress 10.0.0.1 (prive ip adres)

Tunnel source fastethernet 0/1
Tunnel Destination 88.86.86.40 

IP route 192.168.0.0 255.255.255.0 10.0.0.2 (Naar de overkant)

Controle

Show ip route interface tunnel 1

Traceroute:

c:\tracert 192.168.0.100 (pc)

STP 

Switch verbindingen in trunk mode
VLAN Database
Ip routing op MLS

MLS spanning-tree- vlan 10-15 priority 0

Core spannning tree vlan 10-15 priority 4096 

Core backup spanning tree vlan 10-15 priority 8192

Acces switch spanning-tree vlan 10-15 priority 16384


Controle show spanning-tree

TELNET

Interface vlan 1 
Ip adress 10.0.0.5 255.0.0.0
no shutdown

Line vty 0 4 (5 apparaten mogen tergelijk)
Login
Passord Welkom

Hostname router1 Welkom

Openen telnet 172.16.0.2

Controle show users

Beveiliging draadloos

Wi-Fi Protected Access 2 (WPA2



Beveiliging switchport

interface range fasthernet 0/1-24 
switchport mode acces
switchport port-security
switchport port-security maximum 2 (aantal gebruikers)
switchport port-security mac adress sticky 
switchport port -security violation shutdown

TESTEN

show running-config
show ip route
show ip dhcp binding
show vlan brief
show interfaces trunk
show acces-lists
show ip interface tunnel 1
show spanning-tree 
show vtp status

