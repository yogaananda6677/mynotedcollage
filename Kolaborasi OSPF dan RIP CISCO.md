Membuat topologi terlebih dahulu dengan ketentuan 3 router dan 2 PC

menghitung wildcartmask -> dengan cara menguranngi subnet mask dari jaringan yang dituju dengan "255.255.255.255" hasil nilai itulah wildcardmask nya

Setting OSPF (Router 1 kanan)
```
Router(config)#router ospf 1

Router(config-router)#network 192.168.20.0 0.0.0.255 area 0

Router(config-router)#network 10.10.20.0 0.0.0.255 area 0
```

Setting RIP V2 I (Router 0 kiri)
```
Router(config)#router rip

Router(config-router)#version 2

Router(config-router)#no auto-summary

Router(config-router)#network 192.168.10.0

Router(config-router)#network 10.10.10.0

Router(config-router)#end
```
konsep RIP adalah dia menredistribusikaan networknya agar bisa dibaca oleh router

Setting Kolaborasi RIP dan OSPF (Router 2 / tengah)
Setting ke Router 0/kiri :
```
Router#conf t

Enter configuration commands, one per line. End with CNTL/Z.

Router(config)#router rip

Router(config-router)#version 2

Router(config-router)#no auto-summary

Router(config-router)#network 10.10.10.0

Router(config-router)#redistribute ospf 1 metric 1

Router(config-router)#end
```

Setting ke router 1/kanan :
```
Router>en

Router#conf t

Enter configuration commands, one per line. End with CNTL/Z.

Router(config)#router ospf 1

Router(config-router)#network 10.10.20.0 0.0.0.255 area 0

Router(config-router)#redistribute rip subnets

Router(config-router)#end
```

**Tips pastikaan sebelum setting kolaborasi cek ping ke tetangga terlebih dahulu lalu parameter setelah selesai dan berhasil konfigurasi maka akan ada loading** ****

Output Router 0 :
```
Router#show ip route
10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
C 10.10.10.0/24 is directly connected, FastEthernet0/1
L 10.10.10.1/32 is directly connected, FastEthernet0/1
R 10.10.20.0/24 [120/1] via 10.10.10.2, 00:00:19, FastEthernet0/1
192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks
C 192.168.10.0/24 is directly connected, FastEthernet0/0
L 192.168.10.1/32 is directly connected, FastEthernet0/0
R 192.168.20.0/24 [120/1] via 10.10.10.2, 00:00:15, FastEthernet0/1
```

Output Router 2 :
```
Router#show ip route
10.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
C 10.10.10.0/24 is directly connected, FastEthernet0/0
L 10.10.10.2/32 is directly connected, FastEthernet0/0
C 10.10.20.0/24 is directly connected, FastEthernet0/1
L 10.10.20.2/32 is directly connected, FastEthernet0/1
R 192.168.10.0/24 [120/1] via 10.10.10.1, 00:00:26, FastEthernet0/0
O 192.168.20.0/24 [110/2] via 10.10.20.1, 00:00:26, FastEthernet0/1
```

Output Router 1 :
```
Router#show ip route
10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
O E2 10.10.10.0/24 [110/20] via 10.10.20.2, 00:00:07, FastEthernet0/1
C 10.10.20.0/24 is directly connected, FastEthernet0/1
L 10.10.20.1/32 is directly connected, FastEthernet0/1
O E2 192.168.10.0/24 [110/20] via 10.10.20.2, 00:00:07, FastEthernet0/1
192.168.20.0/24 is variably subnetted, 2 subnets, 2 masks
C 192.168.20.0/24 is directly connected, FastEthernet0/0
L 192.168.20.1/32 is directly connected, FastEthernet0/0
```


#mjk #cisco