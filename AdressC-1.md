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













