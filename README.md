<p align="center">

</p>


<h2>Video Demonstration</h2>

- ### [YouTube: Day 15 Subnetting VLSM](https://www.youtube.com/watch?v=048hiEi8FiI)

<h2>Environments and Technologies Used</h2>

- Jeremy's IT Lab Youtube Channel
- Cisco Packet Tracer
  

  
<h2>Operating Systems Used </h2>

- Cisco IOS


<h2>Step-by-Step</h2>

🧮 Step 1: Plan Subnets (VLSM Order)
1. Subnet Assignment Strategy

Start with largest subnet first

Work downward in size:

LAN2 → LAN1 → LAN3 → LAN4 → Point-to-Point

2. Subnet Summary

Network	Prefix	Network Address	Broadcast	Usable Range

LAN2	/25	192.168.5.0	192.168.5.127	.1 – .126

LAN1	/26	192.168.5.128	192.168.5.191	.129 – .190

LAN3	/28	192.168.5.192	192.168.5.207	.193 – .206

LAN4	/28	192.168.5.208	192.168.5.223	.209 – .222

P2P	/30	192.168.5.224	192.168.5.227	.225 – .226

🖥️ Step 2: Configure LAN2 (Largest Subnet)

On R1

enable

configure terminal

interface g0/1

ip address 192.168.5.126 255.255.255.128

no shutdown

do show ip interface g0/1

On PC2

IP: 192.168.5.1

Subnet Mask: 255.255.255.128

Gateway: 192.168.5.126

🖥️ Step 3: Configure LAN1

On R1

interface g0/0

ip address 192.168.5.190 255.255.255.192

no shutdown

do show ip interface g0/0

On PC1

IP: 192.168.5.129

Subnet Mask: 255.255.255.192

Gateway: 192.168.5.190

🖥️ Step 4: Configure LAN3

On R2

enable

configure terminal

interface g0/0

ip address 192.168.5.206 255.255.255.240

no shutdown

do show ip interface g0/0

On PC3

IP: 192.168.5.193

Subnet Mask: 255.255.255.240

Gateway: 192.168.5.206

🖥️ Step 5: Configure LAN4

On R2

interface g0/1

ip address 192.168.5.222 255.255.255.240

no shutdown

do show ip interface g0/1

On PC4

IP: 192.168.5.209

Subnet Mask: 255.255.255.240

Gateway: 192.168.5.222

🔗 Step 6: Configure Point-to-Point Link (R1 ↔ R2)

On R1

interface g0/0/0

ip address 192.168.5.225 255.255.255.252

no shutdown

do show ip interface g0/0/0

On R2

interface g0/0/0

ip address 192.168.5.226 255.255.255.252

no shutdown

do show ip interface g0/0/0

🧭 Step 7: Configure Static Routes

On R2 (Routes to LAN1 & LAN2)

configure terminal

ip route 192.168.5.128 255.255.255.192 192.168.5.225

ip route 192.168.5.0 255.255.255.128 192.168.5.225

do show ip route

On R1 (Routes to LAN3 & LAN4)

configure terminal

ip route 192.168.5.192 255.255.255.240 192.168.5.226

ip route 192.168.5.208 255.255.255.240 192.168.5.226

do show ip route

✅ Step 8: Verify Connectivity

From PC1

ping 192.168.5.209

Expected Result:

First few pings may fail (ARP process)

Then all pings should succeed

🧠 Key Concepts to Remember

1. VLSM Rules

Assign largest subnet first

Avoid wasting IP space

Always account for:

Network address

Broadcast address

2. IP Assignment Rules

First usable → PC

Last usable → Router

3. / Prefix Quick Reference

/25 → 126 hosts

/26 → 62 hosts

/28 → 14 hosts

/30 → 2 hosts

4. Static Routing Logic

Each router must know remote networks

Use:

Next-hop IP or

Exit interface

5. Verification Commands

show ip interface

show ip route

ping

⚡ Exam Tip

When doing VLSM on the CCNA:

Sort by largest → smallest

Allocate sequentially

Double-check:

Overlapping ranges

Correct subnet masks
