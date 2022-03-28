1 Beginsituatie en probleemstelling

In de locatie Bennebroek ligt een bekabeld netwerk. Elk leslokaal is voorzien van werkplekken voor de studenten en de docenten. Deze werkplekken zijn voorzien van vaste pc’s. Ook is in elk lokaal een netwerkprinter aanwezig.

Op de nieuwe locatie in Alkmaar is de realisatie vergevorderd. De lokalen zijn ingericht. Het aanleggen van de bekabeling is afgerond en in de serverruimte is een serverrack geplaatst. In deze ruimte bevindt zich ook de aansluiting naar het internet.

Het onderstaande schema geeft de beginsituatie van de netwerkinfrastructuur weer.

2 Netwerkinfrastructuur

Aanpassingen locatie Bennebroek

Er moet een beveiligde verbinding komen tussen de locaties Bennebroek en Alkmaar.

VOLGENDE

Inrichten locatie Alkmaar

Er moet een internetverbinding komen voor toegang tot het publieke netwerk en daarnaast een beveiligde verbinding met Bennebroek.

Er moeten gescheiden, draadloze netwerken komen voor de leerlingen en docenten. In beide netwerken moeten bestanden centraal kunnen worden opgeslagen en afgedrukt.

Docenten en leerlingen moeten zich aanmelden op het netwerk.

Er moet een netwerk komen voor een toetslokaal. In dit aparte netwerk moeten 24 werkplekken, een toetsserver en een printer worden opgenomen.

VOLGENDE

3 Beheer

Onderhoud van alle apparatuur, behalve de werkstations, moet vanaf een willekeurige beheerpc uitgevoerd kunnen worden.

VOLGENDE

4 Beveiliging

De verbinding tussen Bennebroek en Alkmaar moet worden beveiligd.

Alle nieuw te plaatsen apparatuur moet worden beveiligd.

Het draadloos netwerk moet worden beveiligd.

Er moet een docentennetwerk en een apart leerlingnetwerk komen.

Er moet een apart toetsnetwerk komen met eigen gebruikersaccounts en beveiliging.

Het toetsnetwerk moet volledig worden afgeschermd, behalve voor beheer.

VOLGENDE

5 Globale werkplanning

De planning heeft betrekking op de casus en niet op de gesimuleerde examenopdrachten.

Fase Tijdplanning in uren Opmerkingen

Aanpassen rapport informatiebehoefte 1

Functioneel ontwerp maken op basis van

eisen en wensen 16

Technisch ontwerp maken 32

Testomgeving bouwen 60

Testplan opstellen en testplan uitvoeren 24

VOLGENDE

6 Randvoorwaarden

In de serverruimte is een rack geplaatst.

De aansluiting naar het internet is gerealiseerd.


TECHNISCH 


1 Inleiding

Hieronder vindt u de uitwerking van het functioneel ontwerp in een voor opleidingsinstituut Prestina passend technisch detailontwerp. Dit ontwerp is opgesteld door netwerkspecialist Perfect Network Systems in opdracht van directeur-eigenaar K. Klooster van Prestina. Het ontwerp is een vervolg op het goedgekeurde functioneel ontwerp.

Het netwerk van de bestaande locatie Bennebroek moet worden aangepast om een VPN-verbinding met de locatie Alkmaar mogelijk te maken. Via die verbinding kunnen de beheerders over en weer beheertaken uitvoeren en kunnen de toetsservers met elkaar communiceren. Het netwerk van de nieuwe locatie Alkmaar wordt geheel nieuw ontworpen.


VPN-configuratie

· crypto isakmp policy 10

· encr aes

· authentication pre-share

· group 2

· crypto isakmp key PRESTINA address 120.0.0.10

· crypto ipsec transform-set VPN-SET esp-3des esp-sha-hmac

· crypto map VPN-MAP 10 ipsec-isakmp

· set peer 120.0.0.10

· set transform-set VPN-SET

· match address 110

· interface FastEthernet0/1

· crypto map VPN-MAP

VPN-access-list

· access-list 110 permit ip 172.16.0.0 0.15.255.255 10.0.0.0 0.255.255.255

NAT-access-list

· access-list 101 deny ip 172.16.0.0 0.15.255.255 10.0.0.0 0.255.255.255

· access-list 101 permit ip 172.16.0.0 0.15.255.255 any

NAT-access-list toepassen

· ip nat inside source list 101 interface FastEthernet0/1 overload

Bekabeling en patchkast(en)

De vestiging in Alkmaar wordt opnieuw ingericht. De bekabeling wordt onder supervisie van Perfect Network Systems aangelegd. De servers, router en switches worden in een daarvoor geschikte, afsluitbare ruimte (kast) geplaatst. Deze serverruimte wordt door middel van mechanische ventilatie voldoende koel gehouden en is voorzien van een geschikte aansluiting op het lichtnet.

In elk leslokaal worden access points aangebracht voor het studentennetwerk en voor het docentennetwerk.

Rackserverruimte

Voor de apparatuur in de serverruimte wordt een 19” rack aangebracht.

Daarin wordt de volgende apparatuur geplaatst.

· 1 x switch (L2)

· 1 x switch (L3)

· 1 x router

· 4 x server

IP-plan

Netwerken

· Core-Distributie: 10.10.0.0 /16

· Algemeen: 10.16.0.0 /16

· Studenten: 10.17.0.0 /16

· Docenten: 10.18.0.0 /16

· Toetsing: 10.19.0.0 /16 (ook voor de printer in het toetslokaal)

· Printers: 10.20.0.0 /16 (behalve de printer in het toetslokaal)

· Beheer: 10.31.0.0 /16

IP-adressen

· Routers (LAN): x.y.0.z

· Switches: x.y.10.z

· Printers: x.y.20.z

· Servers: x.y.50.z

· DHCP: x.y.100.z

IP-adressen servers

· Domain controller en DHCP-server: 10.16.50.1 /16

· Server studentennetwerk: 10.17.50.1 /16

· Server docentennetwerk: 10.18.50.1 /16

· Toetsserver: 10.19.50.1 /16

IP-adressen printers:

· PTR01: 10.20.20.1 /16

· PTR02: 10.20.20.2 /16

· PTR Toets: 10.19.20.1 /16

DHCP: 30 adressen uitdelen vanaf 10.x.100.1 voor de VLAN’s 16, 17, 18, 19 en 31.

Pool name Default Gateway Start IP address Subnet mask Number of users

serverpool 10.16.0.1 10.16.100.1 255.255.0.0 30

VLAN17 10.17.0.1 10.17.100.1 255.255.0.0 30

VLAN18 10.18.0.1 10.18.100.1 255.255.0.0 30

VLAN19 10.19.0.1 10.19.100.1 255.255.0.0 30

VLAN31 10.31.0.1 10.31.100.1 255.255.0.0 30

VLAN’s

· Vlan 16: Algemeen

· Vlan 17: Studenten

· Vlan 18: Docenten

· Vlan 19: Toetsing

· Vlan 20: Printers

· Vlan 31: Beheer

· Vlan 88: Black_Hole

· Vlan 99: Native

Alleen op de distributieswitch kunnen VLAN’s worden aangemaakt of verwijderd.

Wachtwoorden

· Console: console

· Telnet: telnet

· Privileged mode: prestina

Core router

Merk, type: Cisco 2811

Hostname: CR02

Interfaces

· FastEthernet0/0 IP 10.10.0.1 /16

· IP nat inside

· FastEthernet0/1 IP 120.0.0.10 /8

· IP nat outside

VPN-configuratie

· crypto isakmp policy 10

· enc aes

· authentication pre-share

· group 2

· crypto isakmp key PRESTINA address 100.0.0.10

· crypto ipsec transform-set VPN-SET esp-3des esp-sha-hmac

· crypto map VPN-MAP 10 ipsec-isakmp

· set peer 100.0.0.10

· set transform-set VPN-SET

· match address 110

· interface FastEthernet0/1

· crypto map VPN-MAP

VPN-access-list

· access-list 110 permit ip 10.10.0.0 0.0.255.255 172.31.0.0 0.0.255.255

· access-list 110 permit ip 10.16.0.0 0.15.255.255 172.31.0.0 0.0.255.255

· access-list 110 permit ip 10.31.0.0 0.0.255.255 172.16.0.0 0.15.255.255

· access-list 110 permit ip host 10.16.50.1 host 172.16.50.1

· access-list 110 permit ip host 10.19.50.1 host 172.19.50.1

NAT-access-list

· access-list 101 deny ip 10.10.0.0 0.0.255.255 172.31.0.0 0.0.255.255

· access-list 101 deny ip 10.16.0.0 0.15.255.255 172.31.0.0 0.0.255.255

· access-list 101 deny ip 10.31.0.0 0.0.255.255 172.16.0.0 0.15.255.255

· access-list 101 deny ip host 10.16.50.1 host 172.16.50.1

· access-list 101 deny ip 10.19.0.0 0.0.255.255 any

· access-list 101 permit ip 10.10.0.0 0.0.255.255 any

· access-list 101 permit ip 10.16.0.0 0.15.255.255 any

NAT-access-list toepassen

· ip nat inside source list 101 interface FastEthernet0/1 overload

Routing

· ip route 10.16.0.0 255.240.0.0 10.10.0.2

· ip route 0.0.0.0 0.0.0.0 FastEthernet0/1

Distributieswitch

Merk, type: Cisco 3560

Hostname: DS02

VTP domain: PRESTINA-2

VTP mode: Server

Interfaces

· F0/1-6: Vlan 16

· F0/7-8: Vlan 17

· F0/9-10: Vlan 18

· F0/11-12: Vlan 19

· F0/13-14: Vlan 20

· F0/15-16: Vlan 31

· F0/17-23: Vlan 88, shutdown

· F0/24: Trunk, allowed vlan(s) 17-18, 20, 31

· G0/1: IP 10.10.0.2 /16

· G0/2: Trunk, allowed vlan(s) 19, 31

· Vlan 16: IP: 10.16.0.1 /16

· Vlan 17: IP: 10.17.0.1 /16

· Vlan 18: IP: 10.18.0.1 /16

· Vlan 19: IP: 10.19.0.1 /16

· Vlan 20: IP: 10.20.0.1 /16

· Vlan 31: IP: 10.31.0.1 /16

· Interface 17 - ip helper-address 10.16.50.1

· Interface 18 - ip helper-address 10.16.50.1

· Interface 31 - ip helper-address 10.16.50.1

Routing

· ip routing

· ip route 0.0.0.0 0.0.0.0 10.10.0.1

Access-lists

Access-list 117

· access-list 117 remark Permit dhcp, deny access to vlan 18 & 19, permit further traffic from vlan 17

· access-list 117 permit udp any any eq bootps

· access-list 117 deny ip 10.17.0.0 0.0.255.255 10.18.0.0 0.0.255.255

· access-list 117 deny ip 10.17.0.0 0.0.255.255 10.19.0.0 0.0.255.255

· access-list 117 permit ip 10.17.0.0 0.0.255.255 any

· Interface VLAN 17

· Ip access-group 117 in

Access-list 119

· access-list 119 remark Permit access to toetsserver Bennebroek, permit access to beheer-vlan Alkmaar en Bennebroek

· access-list 119 permit ip host 10.19.50.1 host 172.19.50.1

· access-list 119 permit ip host 10.19.50.1 10.31.0.0 0.0.255.255

· access-list 119 permit ip host 10.19.50.1 172.31.0.0 0.0.255.255

· access-list 119 permit ip host 10.19.20.1 10.31.0.0 0.0.255.255

· access-list 119 permit ip host 10.19.20.1 172.31.0.0 0.0.255.255

· Interface VLAN 19

· Ip access-group 119 in

Access switch leslokalen

Merk, type: Cisco 2960

Hostname: AS01

VTP mode: Client

Default gateway: 10.31.0.1

Interfaces

· F0/1-16: Vlan 17

· F0/17-18: Vlan 18

· F0/19-20: Vlan 20

· G0/1: Trunk, allowed vlan(s) 17-18, 20, 31

· Vlan 31: IP: 10.31.10.1 /16

Access switch toetslokaal

Merk, type: Cisco 2960

Hostname: AS-T

Default gateway: 10.31.0.1

Interfaces

· F0/1-24: Vlan 19

· G0/2: Trunk, allowed vlan(s) 19, 31

· Vlan 31: IP: 10.31.10.11 /16

Access points studentennetwerk

· SSID Stu

· Authenticactie Wpa2-psk

· Preshared key wifi-stu

Access points docentennetwerk

· SSID Doc

· Authenticactie Wpa2-psk

· Preshared key wifi-doc

Printers

Lokaal Naam IP adres Default gateway

01 PTR01 10.20.20.1 10.20.0.1

02 PTR02 10.20.20.2 10.20.0.1

Enzovoort…

Toetsing PTR-T 10.19.20.1 10.19.0.1

4 Beveiligingsinfrastructuur

Inbraak- en toegangsbeveiliging

De servers zijn geplaatst in een afgesloten ruimte die alleen toegankelijk is voor de beheerders.

Internet- en firewallbeveiliging

Vanaf de computers en de server in het toetslokaal is er geen toegang tot netwerken buiten het toetslokaal. De server en de printer zijn echter wel te benaderen door de beheerders in Alkmaar en Bennebroek.

Vanaf alle plekken buiten het toetslokaal is wel toegang tot internet.

De volgende poorten dienen te zijn geopend.

Interne poorten

80 (http)

443 (https)

53 (dns)

De firewall dient de volgende poorten open te hebben voor het opzetten van een VPN-verbinding.

Externe poorten

500 (isakmp)

50 (esp)

80 (http)

5 Kostenraming inrichting serverruimte

Switch L2: € 380,62

Switch L3: € 3.280,77

Router: € 641,83

Servers (4 x 1565,89): € 6.263,56

Totaal excl. btw: € 10.566,78