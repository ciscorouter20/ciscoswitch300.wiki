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
