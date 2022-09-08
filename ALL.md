DHCP

DHCP pool aanmaken: Ip dhcp pool kamer12 ( naam ) Network 192.168.50.0 255.255.255.0 Default router 192.168.50.1

Nu aangeven welke adressen niet in de DHCP mogen Ip dhcp excluded-adress 192.168.50.1 192.168.50.49 Ip dhcp excluded-adress 192.168.50.200 192.168.50.254

RIP Aangeven welke netwerker de router mag adverteren. Dit zijn alle netwerken die op de router zijn aangesloten: Router rip network 10.0.0.0 network 40.0.0.0 network 60.0.0.0

De routeringstabel opvragen

DHCP pool vlan 20 Default router 10.0.0.1 Network 10.0.0.0 255.0.0.0 Exit

Ip dhcp pool vlan 20 Default router 10.0.0.1 Network 10.0.0.0 255.0.0.0 Interface fastethernet 0/2 Switchport acces vlan 20 Interface vlan 20 Ip address 10.0.0.2 255.0.0.0

Show ip route``

---------------------------------------------------------------------------------------------------------------------------------------------------------
Acceslist standaard:

Accelist maken:

Acces-list 1 deny 192.168.0.0 0.0.0.255 Acces- list 1 permit any Accelist toevoegen aan interface:

Interface Fastethernet 0/1 Ip acces-group 1 in/out

Acces list extented:

Acceslist maken:

Acces-list 100 deny ip 192.168.0.0 0.0.0.255 10.0.0.0 0.0.0.255 acces-list 100 permit ip 192.168.0.0 0.0.0.255 any Acceslist toevoegen aan interface: Interface fastethernet 0/1 ip acces-group 100 in/out

Naar ene lokale host wijzen:

Acces-list 105 deny ip 172.16.0.0 0.0.255.255 host 10.0.0.5 (bijvoorbeeld pc) Acces-list 105 permit ip 172.16.0.0 0 .0.255.255 any

Toekennen van een poortnummer:

Acceslist 100 permit tcp (POP3) 172.30.0.0 0.0.255.255 host 10.0.0.20 eq 80

De rest uitsluiten:

Acces-list 100 deny tcp any host 10.0.0.20 eq 80 Het ip verkeer toegang geven tot alle overige services:

acces-list permit 100 ip any any

Controleren van de acceslist:

show running config
---------------------------------------------------------------------------------------------------------------------------------------------------------
VPN GRE

Ip route 0.0.0.0 0.0.0.0 fastethernet 0/1 vooraf

Interface fastethernet 0/1 Ip adress 62.60.60.40 (publieke adres) 255.255.255.0

Interface tunnel 1 Ip adress 10.0.0.1 (prive ip adres)

Tunnel source fastethernet 0/1 Tunnel Destination 88.86.86.40

IP route 192.168.0.0 255.255.255.0 10.0.0.2 (Naar de overkant)

Controle

Show ip route interface tunnel 1

Traceroute:

c:\tracert 192.168.0.100 (pc)

STP

Switch verbindingen in trunk mode VLAN Database Ip routing op MLS

MLS spanning-tree- vlan 10-15 priority 0

Core spannning tree vlan 10-15 priority 4096

Core backup spanning tree vlan 10-15 priority 8192

Acces switch spanning-tree vlan 10-15 priority 16384

Controle show spanning-tree

TELNET

Interface vlan 1 Ip adress 10.0.0.5 255.0.0.0 no shutdown

Line vty 0 4 (5 apparaten mogen tergelijk) Login Passord Welkom

Hostname router1 Welkom

Openen telnet 172.16.0.2

Controle show users

Beveiliging draadloos

Wi-Fi Protected Access 2 (WPA2

Beveiliging switchport

interface range fasthernet 0/1-24 switchport mode acces switchport port-security switchport port-security maximum 2 (aantal gebruikers) switchport port-security mac adress sticky switchport port -security violation shutdown
---------------------------------------------------------------------------------------------------------------------------------------------------------
TESTEN

show running-config show ip route show ip dhcp binding show vlan brief show interfaces trunk show acces-lists show ip interface tunnel 1 show spanning-tree show vtp status
---------------------------------------------------------------------------------------------------------------------------------------------------------
NAT Aangeven welke kant als inside en welke als outside gedefineerd moet worden. Inside is prive nummer en outside publiek netwerk. Inside

Interface fastethernet 0/0 Ip adress 10.0.0.1 255.0.0.0 Ip nat inside

Outside

Interface fasthernet 0/1 Ip adress dhcp Ip nat outside

Voor het activeren van NAT moeten we eerst een acceslist aanmaken voor nu een normale acceslist geen extended.

Acces-list 1 permit any

Acceslist toevoegen aan het NAT Ip nat inside source list 1 interface fastethernet 0/1 overload

OVERLOAD STAAT VOOR DAT HET PUBLIEKE IP ADRES WORDT GEDEELD MET ANDERE PRIVE ADRESSEN.

De ip-adressen van de router opvragen Show ip interface brief

Ip adres koppelen aan publieke ip adressen via NAT genaamd Static NAT

Ip nat inside source static 10.0.0.0 ( prive ip) 88.86.86.40 (publiek)

---------------------------------------------------------------------------------------------------------------------------------------------------------
Router ospf 1 Network 10.0.0.0 0.255.255.255 area 0 Network 11.0.0.0 0.255.255.255 area 0 Network 12.0.0.0 0.255.255.255 area 0 Network 13.0.0.0 0.255.255.255 area 0

Voor elke router
---------------------------------------------------------------------------------------------------------------------------------------------------------
Router backup 

Het toekennen van werkelijke ip adres: Interface fastethernet 0/0 Ip address 192.168.0.10 255.255.255.0

Het virtuele adres voor group 1: Standby 1 ip 192.168.0.1

Prioritynummer instellen:

Standby 1 priority 105 bij router 2 100

Preemt instellen:

Standby 1 preemt
---------------------------------------------------------------------------------------------------------------------------------------------------------
Switchport security De poorten moeten eerst in acces mode worden gezet Interface range fastethernet 0/1-24 switchport mode acces

De beveiliging moet nu geactiveerd worden Switchport port-security

Het aantal gebruikers wat maximaal is toegestaan. Switport port-security maxium 2

Aangeven dat de mac-adressen opgeslagen moeten worden Switchport port security mac adress sticky

Als er een overtreding wordt gedecteerd moet de poort direct geblokkeerd worden Switchport port security violation shutdown

Aangeven welke vlans toegestaan zijn op de de verbinding Interface gigaethernet 0/1 switchport trunk allowed vlan 5,10,15,20,25

Controleren welke vlans op trunk zitten Show interfaces trunk
Track instellen op welke geen backup moet krijgen Standby 1 track fastethernet 0/1
