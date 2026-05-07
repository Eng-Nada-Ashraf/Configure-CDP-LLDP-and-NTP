# Configure-CDP-LLDP-and-NTP# 🌐 Configure CDP, LLDP, and NTP Lab

## 📌 Overview
This lab demonstrates the configuration and verification of:
- 🔍 CDP (Cisco Discovery Protocol)
- 🌍 LLDP (Link Layer Discovery Protocol)
- 🕒 NTP (Network Time Protocol)

The lab focuses on device discovery and time synchronization between network devices.

---

# 🎯 Objectives

✅ Configure CDP on Cisco devices  
✅ Configure LLDP for neighbor discovery  
✅ Configure NTP for time synchronization  
✅ Verify neighboring devices information  
✅ Verify clock synchronization  

---

# 🛠️ Technologies Used

- 🖥️ Cisco Packet Tracer / GNS3
- 🌐 Cisco Routers & Switches
- 📡 CDP Protocol
- 🔗 LLDP Protocol
- 🕒 NTP Protocol
- 💻 Cisco CLI

---

# 🗺️ Network Topology
R1 -------- SW1 -------- R2

---

# ⚙️ CDP Configuration

## 🔹 Enable CDP Globally
configure terminal
cdp run

## 🔹 Enable CDP on Interface
interface g0/0
cdp enable

---

# 🌍 LLDP Configuration

## 🔹 Enable LLDP Globally
configure terminal
lldp run

## 🔹 Enable LLDP Transmission & Reception
interface g0/0
lldp transmit
lldp receive

---

# 🕒 NTP Configuration

## 🔹 Configure NTP Server
configure terminal
ntp server 192.168.1.1

## 🔹 Set Timezone
clock timezone EGY 2

---

# 🔍 Verification Commands

## 👥 Check CDP Neighbors
show cdp neighbors

## 🌍 Check LLDP Neighbors
show lldp neighbors

## 🕒 Check NTP Status
show ntp status

## ⏰ Check Current Clock
show clock

---

# 📊 Results

- ✅ CDP neighbors discovered successfully
- ✅ LLDP neighbor information exchanged
- ✅ Devices synchronized with NTP server
- ✅ Accurate network time achieved

---

# 📚 Key Concepts Learned

📌 Device Discovery  
📌 Neighbor Advertisement  
📌 Network Time Synchronization  
📌 CDP vs LLDP  
📌 NTP Configuration & Verification  

---

# 👩‍💻 Author

Nada Ashraf

## 🔗 GitHub
https://github.com/Eng-Nada-Ashraf?tab=overview&from=2026-05-01&to=2026-05-07
