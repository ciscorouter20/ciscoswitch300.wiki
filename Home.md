Acceslist standaard:

Accelist maken:

Acces-list 1 deny 192.168.0.0 0.0.0.255 
Acces- list 1 permit any
Accelist toevoegen aan interface:

Interface Fastethernet 0/1
Ip acces-group 1 in/out

Acces list extented:

Acceslist maken:

Acces-list 100 deny             ip 192.168.0.0  0.0.0.255 10.0.0.0  0.0.0.255
acces-list 100 permit          ip 192.168.0.0  0.0.0.255 any
Acceslist toevoegen aan interface: 
Interface fastethernet 0/1
ip acces-group 100 in/out

Naar ene lokale host wijzen:

Acces-list 105 deny            ip 172.16.0.0  0.0.255.255 host 10.0.0.5 (bijvoorbeeld pc)
Acces-list 105 permit         ip 172.16.0.0 0 .0.255.255 any

Toekennen van een poortnummer:

Acceslist 100 permit tcp (POP3) 172.30.0.0  0.0.255.255 host 10.0.0.20 eq 80

De rest uitsluiten:

Acces-list 100 deny tcp any host 10.0.0.20 eq 80

Het ip verkeer toegang geven tot alle overige services:

acces-list permit 100 ip any any

Controleren van de acceslist:

Show running-config
VPN GRE

LET OP VOOR JE GAAT BEGINNEN MET DE GRE TUNNEL ZORG DAT JE KAN PINGEN VAN ROUTER NAAR ROUTER EN ZORG DAT ALLES OP DEFAULT ROUTE STAAT ZO DOE JE DAT:

ip route 0.0.0.0 0.0.0.0 fastethernet 0/1
VPN tunnel aanmaken:
Interface tunnel 1
Ip address 10.0.0.1 255.0.0.0 (10.0.0.1 is prive ip adres van de andere kant van de verbinding)
Tunnel source fastethernet 0/1
Tunnel destination 88.86.86.40   (88.86.86.40 is publeike ip adres van de andere van de verbinding) 

Route naar de destination waar je heen wilt opgeven:

ip route 192.168 .0.0 255.255.255.0 10.0.0.2  
(eerste switch die je tegen komt vervolgens het ip adres) (alle ipadressen die je tijdens de route tegenkomt om naar je bestemming te komen.

GRE TUNNEL CONTROLEREN:

show ip interface tunnel 1

VTP

SWITCH 1 een domein naam geven en een server

Vtp domain infra-les.nl
Vtp mode server
De andere switches het domein laten joinen en zetten in client mode
Vtp domain infra-les.nl
Vtp mode client
 
TELNET

Toetstaan dat er vijf systemen kunnen inloggen en inloggen
In de switch: line vty 0 4
Login
password Welkom
Telnet sessie openen in CMD van de computer
telnet 172.16.0.2 (router)

VLAN

VLAN OVERZICHT BEKIJKEN:

Show vlan brief

Per poort angeven welk vlan er in gebracht moet worden.
Interface range fasthernet 0/1-12
switchport acces vlan 10

Interface fastethernet 0/13-24
Switchport acces vlan 20

Subinterface aanmaken op een router met VLAN:
Interface gigaethernet 0/1.10
Encaspulation dotIQ 10 ( VLAN) 
Ip adress 192.168.10.1 255.255.255.0

Interface in trunk mode zetten

interface gigaethernert 0/1 
Switchport mode trunk

Vlan een naam geven
Vlan 100
Name logistiek

Multilayer switch activeren als virtuele router
Ip routing

VLAN aanmaken en Ip adres geven:
Interface range fastethernet 0/1-12 
switchport acces vlan 10
Interface vlan 10
Ip adress 192.168.10.1 255.255.255.0

In een multilayer switch een aantal poorten in trunk mode zetten
Interface range gigaethernet 1/0/1-4
Switchport trunk encapsulation dot1q
Switchport mode trunk

In een multilayer switch een switchpoort omzetten in een normale poort.
Interface fasthethernet 0/1
No switchport

Switchport security
De poorten moeten eerst in acces mode worden gezet
Interface range fastethernet 0/1-24
switchport mode acces

De beveiliging moet nu geactiveerd worden
Switchport port-security

Het aantal gebruikers wat maximaal is toegestaan.
Switport port-security maxium 2

Aangeven dat de mac-adressen opgeslagen moeten worden 
Switchport port security mac adress sticky 

Als er een overtreding wordt gedecteerd moet de poort direct geblokkeerd worden
Switchport port security violation shutdown

Aangeven welke vlans toegestaan zijn op de de verbinding
Interface gigaethernet 0/1
switchport trunk allowed vlan 5,10,15,20,25

Controleren welke vlans op trunk zitten
Show interfaces trunk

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












NAT
Aangeven welke kant als inside en welke als outside gedefineerd moet worden. Inside is prive nummer en outside publiek netwerk.
Inside

Interface fastethernet 0/0
Ip adress 10.0.0.1 255.0.0.0
Ip nat inside

Outside

Interface fasthernet 0/1
Ip adress dhcp
Ip nat outside

Voor het activeren van NAT moeten we eerst een acceslist aanmaken voor nu een normale acceslist geen extended. 

Acces-list 1 permit any

Acceslist toevoegen aan het NAT
Ip nat inside source list 1 interface fastethernet 0/1 overload

OVERLOAD STAAT VOOR DAT HET PUBLIEKE IP ADRES WORDT GEDEELD MET ANDERE PRIVE ADRESSEN. 

De ip-adressen van de router opvragen
Show ip interface brief

Ip adres koppelen aan publieke ip adressen via NAT genaamd Static NAT

Ip nat inside source static 10.0.0.0 ( prive ip) 88.86.86.40 (publiek) 





















VPN IPSEC
Accelist toevoegen is noodzakelijk om aan te geven welke netwerken via de VPN verbonden gaan worden.

LET OP VOOR JE GAAT BEGINNEN MET DE GRE TUNNEL ZORG DAT JE KAN PINGEN VAN ROUTER NAAR ROUTER EN ZORG DAT ALLES OP DEFAULT ROUTE STAAT ZO DOE JE DAT:


Acces-list 100 permit ip 172.16.0.0  0.0.255.255 192.168.0.0  0.0.0.255 

Authenticaties van ISAKAMP wordt ingesteld op PRE-SHARED-KEY hoe:

crypto isakmp policy 1
authentication pre-share

De sleutel instellen en geef aan met welke router de sleutel uitgewissel zal worden voorbeeld GEHIEM

crypto isakmp key GEHEIM address 88.86.86.40

De transform set nu bepalen voor de IPSEC-tunnel Voorbeeld MIJNSET. We kiezen voor ah-sha-hmac
Crpyto ipsec transform-set MIJNSET ah-sha-hmac

NU moeten de instellingen gebundeld worden in de map:

crpyto map MIJNMAP 1 ipsec-isakmp
Set peer 88.86.86.40 (ip adres van de andere kant van de verbinding).
set transform-set MIJNSET
match address 100 (accelist nummer die je hebt gebruikt)

Aangeven van de VPN instellingen aan een routerport einde

Interface fastethernet 0/1
Crypto map MIJNMAP

Controleren van VPN verbinding of deze actief is:

show crypto isakmp sa


Router backup
Het toekennen van werkelijke ip adres:
Interface fastethernet 0/0
Ip address 192.168.0.10 255.255.255.0

Het virtuele adres voor group 1: 
Standby 1 ip 192.168.0.1 


Prioritynummer instellen:

Standby 1 priority 105 bij router 2 100

Preemt instellen:

Standby 1 preemt


Track instellen op welke geen backup moet krijgen
Standby 1 track fastethernet 0/1















