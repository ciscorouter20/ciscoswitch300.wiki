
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

