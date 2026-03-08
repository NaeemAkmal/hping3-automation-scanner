# 🛡️ Hping3 Stealth Enumeration Automator

This Python script automates the **Network Enumeration** phase of a penetration test. It was developed to identify open ports and services on a target machine while employing advanced stealth techniques to bypass security measures.

## 🚀 Key Features (Enumeration & Evasion)
- **TCP SYN Scan:** Automated probing of ports 1-1024 to map the attack surface.
- **XMAS Tree Scan:** Stealthy scanning using a combination of FIN, PSH, and URG flags.
- **Firewall Evasion:** - **Packet Fragmentation:** Uses MTU 16 and standard fragmentation (`-f`) to slip past IDS/IPS.
  - **IP Decoy:** Supports both single decoy IP (171.124.180.173) and 10x random source spoofing to hide the attacker's identity.
  - **Source Port Manipulation:** Masquerades traffic as DNS queries using Port 53.
- **Idle/Zombie Scan:** Performs advanced scanning via a silent third-party host (Zombie) to remain completely anonymous.



## 📋 Prerequisites
- **OS:** Kali Linux / Parrot OS
- **Tool:** `hping3` (must be installed)
- **Language:** Python 3.x
- **Access:** Root/Sudo privileges required for raw packet crafting.

## 💻 Usage
1. Clone the repository.
2. Run the script with sudo:
   ```bash
   sudo python3 hyping_enum_scan.py
