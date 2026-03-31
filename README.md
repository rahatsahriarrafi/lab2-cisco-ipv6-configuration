# 🔧 Cisco IPv6 Configuration Lab

## 📌 Overview
This lab demonstrates configuration, verification, and troubleshooting of IPv6 addressing between two Cisco routers using GigabitEthernet interfaces.

---

## 🎯 Lab Objective
To configure IPv6 addresses, enable routing, and verify connectivity between routers.

---

## 🖥️ Topology
R1 ↔ R2 (GigabitEthernet0/0/0)

- R1: 2001:abcd:abcd::1/64  
- R2: 2001:abcd:abcd::2/64  
- Loopback (R2): 2001::5/64  

---

## ⚙️ Configuration

### 🔹 R1 Configuration
enable
configure terminal
hostname R1

ipv6 unicast-routing

interface GigabitEthernet0/0/0
ipv6 address 2001:abcd:abcd::1/64
no shutdown


---

### 🔹 R2 Configuration
enable
configure terminal

ipv6 unicast-routing

interface GigabitEthernet0/0/0
ipv6 address 2001:abcd:abcd::2/64
no shutdown

interface loopback0
ipv6 address 2001::5/64


---

## 🔍 Verification

### Show IPv6 Interface Summary
show ipv6 interface brief


✔ Example Output:
- GigabitEthernet0/0/0 → up/up  
- Loopback0 → up/up  

---

### Key Observations
- Link-local address (FE80::) is automatically generated  
- Global IPv6 address is manually assigned  

---

## 🧪 Connectivity Test
ping 2001:abcd:abcd::2
ping 2001:abcd:abcd::1


---

## ⚠️ Troubleshooting

Common issues:
- Missing `ipv6 unicast-routing`
- Interface shutdown (use `no shutdown`)
- Wrong command:
show ipv6 b ❌
show ipv6 interface brief ✅


---

## 🧠 Key Learnings
- IPv6 configuration on routers  
- Difference between link-local and global address  
- Interface status verification  
- Troubleshooting IPv6 commands  

---

## 🚀 Author
Rahat Sahriar Rafi