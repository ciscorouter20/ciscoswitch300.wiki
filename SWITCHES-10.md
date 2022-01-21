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