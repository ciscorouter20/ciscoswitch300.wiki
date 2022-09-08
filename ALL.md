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

Show running-config