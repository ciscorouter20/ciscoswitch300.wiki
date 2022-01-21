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

