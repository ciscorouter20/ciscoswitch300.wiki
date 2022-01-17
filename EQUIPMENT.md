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
