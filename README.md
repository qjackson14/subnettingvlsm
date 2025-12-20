<p align="center">

</p>


<h2>Video Demonstration</h2>

- ### [YouTube: Day 15 Subnetting VLSM]([https://www.youtube.com/watch?v=048hiEi8FiI)

<h2>Environments and Technologies Used</h2>

- Jeremy's IT Lab Youtube Channel
- Cisco Packet Tracer
  

  
<h2>Operating Systems Used </h2>

- Cisco IOS


<h2>Step-by-Step</h2>
- LAN1 Network Address: 192.168.5.0/25 Broadcast Address: 192.168.5.127/25 First Usable Address: 192.168.5.1/25 Last Usable Address: 192.168.5.126/25

- Set R1 G0/1 interface to last usable IP Address 192.168.5.126/25 

- Set PC2 IP address to first usable 192.168.5.1/25  Subnet Mask: 255.255.255.128

- LAN2 Network Address: 192.168.5.128/26 Broadcast Address: 192.168.5.191/26 First Usable Address 192.168.5.129/26 Last Usable Address: 192.168.5.190/26

- Set R1 G0/0 interface to last usable IP Address 192.168.5.190/26

- Set PC1 IP Address to first usable 192.168.5.129/26 Subnet Mask: 255.255.255.192

- LAN3 Network Address: 192.168.5.192/28 Broadcast Address 192.168.5.207/28 First Usable Address: 192.168.5.193/28 Last Usable Address: 192.168.5.206/28

- Set R2 G0/0 interface to last usable IP Address 192.168.5.206/28

- Set Pc3 IP Address to first usable: 192.168.5.193/28   Subnet Mask: 255.255.255.240

- LAN4 Network Address: 192.168.5.208/28 Broadcast Address: 192.168.5.223/28 First Usable Address: 192.168.5.209 Last Usable Address: 192.168.5.222/28

- Set G0/1 interface to last usable IP Address 192.168.5.222/28
  
- Set PC4 IP Address to first usable: 192.168.5.209/28 Subnet Mask: 255.255.255.240

- Set R1 G0/0/0 interface IP Address 192.168.5.225/30

- Set R2 G0/0/0 interface IP Address 192.168.5.226

- Configured static route for R1 to PC3 with ip route 192.168.5.192 255.255.255.240 using R2 192.168.5.226 as next hop

- Configured static route for R1 to PC4 with ip route 192.168.5.208 255.255.255.240 using R2 192.168.5.226 as next hop

- Used command do show ip route to verify

- Configured static route for R2 to PC1 with ip route 192.168.5.128 255.255.255.192 using R1 192.168.5.225 as next hop

- Configured static route for R2 to PC2 with ip route 192.168.5.0 255.255.255.128 using R1 192.168.5.225 as next hop

- Used PC1 to ping PC4 to verify
