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
