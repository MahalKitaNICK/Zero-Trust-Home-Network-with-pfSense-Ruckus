# Zero-Trust-Home-Network-with-pfSense-Ruckus

# 🔐 Enterprise Home Cybersecurity Lab

## 📌 Objective

The Enterprise Home Cybersecurity Lab project was designed to build and secure a real-world enterprise-style home network environment using pfSense, VLAN segmentation, Ruckus enterprise wireless infrastructure, and cybersecurity best practices.

The primary goal of this project was to create a secure, scalable, and family-safe network capable of isolating devices, protecting IoT systems, implementing Zero Trust concepts, and gaining hands-on experience in networking and cybersecurity operations.

This project also helped strengthen practical skills in firewall management, VLAN architecture, wireless networking, DNS filtering, and troubleshooting within a production-like environment.

---

# 🖥️ Environment

| Device / Technology | Purpose |
|---|---|
| Netgate 2100 | pfSense+ Security Gateway |
| Ruckus R650 Access Points | Enterprise Wireless Infrastructure |
| Synology DS923+ | NAS / Backups |
| VLAN Segmentation | Network Isolation |
| pfBlockerNG | DNS Filtering & Threat Blocking |
| VPN + IDS/IPS | Secure Remote Access |
| Smart Home VLANs | IoT Isolation |
| Kids VLAN | Family-Safe Network |

---

# 🧠 Skills Learned

- VLAN Segmentation & Network Isolation
- pfSense Firewall Administration
- Enterprise Wi-Fi Deployment
- Network Troubleshooting
- DNS Filtering & Security
- Zero Trust Networking Concepts
- DHCP & NAT Configuration
- Wireless Network Optimization
- Security Hardening
- IoT Security Practices
- Documentation & Network Design

---

# 🛠️ Tools Used

- pfSense+
- Netgate 2100
- Ruckus Unleashed
- Wireshark
- pfBlockerNG
- Synology DSM
- OpenVPN / WireGuard
- Windows & Linux Systems

---

# 🌐 Network Architecture

```text
                    INTERNET
                        │
                  ISP MODEM
                        │
                  ┌──────────┐
                  │ pfSense  │
                  │ Netgate  │
                  └────┬─────┘
                       │
          ┌────────────┼────────────┐
          │            │            │
        MAIN         IoT          KIDS
      VLAN 10      VLAN 20      VLAN 40
          │            │            │
      Trusted       SmartHome   Restricted
      Devices       Devices     Devices
```

---

# 🔥 Key Features

## ✅ VLAN Segmentation
Implemented multiple VLANs to separate trusted devices, IoT systems, guest access, and children’s devices.

## ✅ Enterprise Wireless
Configured Ruckus enterprise-grade wireless access points with multiple SSIDs mapped to VLANs.

## ✅ DNS Security
Implemented DNS filtering using pfBlockerNG to block malicious domains and improve family-safe browsing.

## ✅ IoT Isolation
Separated smart home devices from trusted systems to reduce attack surface and improve network security.

## ✅ Firewall Security
Created firewall rules to control inter-VLAN communication and enforce least-privilege access.

---

# 📸 Project Screenshots

## 🔹 Ref 1: Network Topology
(Add screenshot here)

Description:
Overview of the enterprise-style home network architecture and VLAN segmentation.

---

## 🔹 Ref 2: pfSense Dashboard
(Add screenshot here)

Description:
Main pfSense dashboard showing interface status, firewall services, and system monitoring.

---

## 🔹 Ref 3: Ruckus Wireless Configuration
(Add screenshot here)

Description:
Enterprise Wi-Fi configuration with VLAN-tagged SSIDs.

---

## 🔹 Ref 4: Firewall Rules
(Add screenshot here)

Description:
Firewall rules controlling traffic between VLANs and securing IoT devices.

---

# 🚀 Future Improvements

- Deploy SIEM monitoring
- Add IDS/IPS tuning
- Implement centralized logging
- Create automated security alerts
- Add VPN remote access users
- Expand Zero Trust policies

---

# 📚 Lessons Learned

This project strengthened my understanding of enterprise networking, cybersecurity operations, and troubleshooting in a real-world environment. It also improved my confidence in designing secure network architectures and documenting technical projects professionally.

---

# 👩🏻‍💻 Author

## Jhoana Craig

Cybersecurity Graduate • U.S. Navy • Home Lab Engineer • Founder of JN CORE TECHNOLOGIES 🌊
