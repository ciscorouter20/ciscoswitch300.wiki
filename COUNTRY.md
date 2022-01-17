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

