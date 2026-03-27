Langkah-langkah :
1. Membuat Topologi jaringan dengan 3 router dan 2 PC
2. Bagian Kiri adalah Static dan bagian kanan adalah RIP
3. Setelah membuat topologi masuk bagian console pada PC dan setting ip address nya
	```
	PC 1 -->
	PC1> ip 192.168.10.2/24 192.168.10.1
	Checking for duplicate address...
	PC1 : 192.168.10.2 255.255.255.0 gateway 192.168.10.1
	
	PC 2-->
	PC2> ip 192.168.20.2/24 192.168.20.1
	Checking for duplicate address...
	PC2 : 192.168.20.2 255.255.255.0 gateway 192.168.20.1

	```
4. Setelah konfigurasi IP PC maka selanjutnya  buka winbox 
5. Ada 2 opsi yang pertama hapus konfigurasi lama aatau silahkan restart mikrotik
6. Setelah semua selesai pastikan berikan identify router agar tidak terjadi kesalahan dalam konfigurasi
7. Berikan alamat ip pada R1, R3, R2 dengan mengacu pada topologi yang sudah ada dan pastikan ether tidak tertukar
8. Lakukan pengetesan antar tetangga saja untuk memastikan bahwa router antar tetangga sudah siap atau tidak terjadi kesalahan dalam konfigurasi, ini juga penting untuk pencegahan masalah dasar
9. Konfigurasi IP static pada router 1 dengan memberikan alamat ip yang akan dituju : 192.168.20.0/24 dan 10.10.20.0/24 via ether2 --> ganti gateway dengan ip  spesifik "10.10.10.2" karenaa tadi tidak detect ip next hopnya
10. Konfigurasi IP static pada router 3 (tengah) ip static 192.168.10.0/24 via ip spesifik 10.10.10.1 dan aktifkan RIP nya ke ether 2_R2 dan pastikan centang redistributed connected dan static karena jika tidak dicentang staticnya tidak akan tahu jalurnya
11. Konfigurasi RIP pada raouter 2 (kanan) pastikan mencentang redistributed connected dan static dan registrasikan ke 2 ip ke RIP
12. cek ping antar pc

```
PC 1 :
PC1> show ip

NAME        : PC1[1]
IP/MASK     : 192.168.10.2/24
GATEWAY     : 192.168.10.1
DNS         : 
MAC         : 00:50:79:66:68:00
LPORT       : 10026
RHOST:PORT  : 127.0.0.1:10027
MTU         : 1500

PC1> ping 192.168.20.2

84 bytes from 192.168.20.2 icmp_seq=1 ttl=61 time=2.608 ms
84 bytes from 192.168.20.2 icmp_seq=2 ttl=61 time=1.734 ms
84 bytes from 192.168.20.2 icmp_seq=3 ttl=61 time=1.842 ms
84 bytes from 192.168.20.2 icmp_seq=4 ttl=61 time=1.755 ms
84 bytes from 192.168.20.2 icmp_seq=5 ttl=61 time=2.003 ms
```

```
PC 2

PC2> show ip

NAME        : PC2[1]
IP/MASK     : 192.168.20.2/24
GATEWAY     : 192.168.20.1
DNS         : 
MAC         : 00:50:79:66:68:01
LPORT       : 10028
RHOST:PORT  : 127.0.0.1:10029
MTU         : 1500

PC2> ping 192.168.10.2

84 bytes from 192.168.10.2 icmp_seq=1 ttl=61 time=2.380 ms
84 bytes from 192.168.10.2 icmp_seq=2 ttl=61 time=2.010 ms
84 bytes from 192.168.10.2 icmp_seq=3 ttl=61 time=1.917 ms
84 bytes from 192.168.10.2 icmp_seq=4 ttl=61 time=2.311 ms
84 bytes from 192.168.10.2 icmp_seq=5 ttl=61 time=1.995 ms
```




