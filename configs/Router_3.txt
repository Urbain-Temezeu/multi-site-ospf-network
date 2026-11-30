R3#sh running-config 
Building configuration...

Current configuration : 1559 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname R3
!
!
!
enable secret 5 <REDACTED>
!
!
!
!
!
!
ip cef
no ipv6 cef
!
!
!
!
license udi pid CISCO2911/K9 sn FTX152469X7-
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface GigabitEthernet0/0
 description Link to R1
 ip address 10.0.0.10 255.255.255.252
 duplex auto
 speed auto
!
interface GigabitEthernet0/1
 description LAN Branch 2
 ip address 192.168.50.1 255.255.255.0
 ip helper-address 10.0.0.5
 ip helper-address 10.0.0.9
 duplex auto
 speed auto
!
interface GigabitEthernet0/2
 description Link to R2
 ip address 10.0.0.6 255.255.255.252
 duplex auto
 speed auto
!
interface Serial0/0/0
 ip address 10.0.0.13 255.255.255.252
 clock rate 2000000
!
interface Serial0/0/1
 no ip address
 clock rate 2000000
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 router-id 3.3.3.3
 log-adjacency-changes
 passive-interface GigabitEthernet0/1
 network 192.168.50.0 0.0.0.255 area 0
 network 10.0.0.4 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 default-information originate
!
ip classless
ip route 0.0.0.0 0.0.0.0 10.0.0.14 
!
ip flow-export version 9
!
!
!
banner motd ^C Authorized access only. Unauthorized access is prohibited. ^C
!
!
!
!
line con 0
 password 7 <REDACTED>
 login
!
line aux 0
!
line vty 0 4
 password 7 <REDACTED>
 login
 transport input telnet
line vty 5 15
 password 7 <REDACTED>
 login
 transport input telnet
!
!
!
end

R3#
R3#