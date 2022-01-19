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