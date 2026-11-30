# VOIP
[![Voix sur IP — VLAN & CME Lab](assets/banner.svg)](assets/banner.svg)

![status](https://img.shields.io/badge/STATUS-OPERATIONAL-00ffb0?style=for-the-badge&labelColor=010b0e)
![domain](https://img.shields.io/badge/DOMAIN-tri.com-00e5ff?style=for-the-badge&labelColor=010b0e)
![platform](https://img.shields.io/badge/PLATFORM-Cisco%20Packet%20Tracer-0078d4?style=for-the-badge&labelColor=010b0e)
![vlans](https://img.shields.io/badge/VLANS-10%20%7C%2050%20%7C%2099-ffb703?style=for-the-badge&labelColor=010b0e)
![phones](https://img.shields.io/badge/IP%20PHONES-3%20REGISTERED-00ffb0?style=for-the-badge&labelColor=010b0e)
![operator](https://img.shields.io/badge/OPERATOR-A--straya-00ffb0?style=for-the-badge&labelColor=010b0e)

### `R1(config)# telephony-service` — VLAN segmentation + Cisco CME voice lab

*A small training network: data and voice properly separated on their own VLANs, routed inter-VLAN by a 2811 router, with three Cisco IP phones registering to a Call Manager Express instance running on that same router.*

```
+ [BOOT]    S1 (2960) ..................................... ONLINE
+ [BOOT]    R1 (2811 + CME) ............................... ONLINE
+ [BOOT]    IP Phone 0 / 1 / 2 ............................ REGISTERING...
+ [OK]      DHCP leases issued on VLAN 10 and VLAN 50
+ [OK]      ephone-dn 1010 / 1020 / 1030 bound to handsets
+ [OK]      Call test between phones .......................... SUCCESS
```

---

## `0x00` — Briefing

This is a Cisco Packet Tracer TP ("Travaux Pratiques") that builds a working **Voice over IP** setup from scratch: VLAN segmentation for trainees vs. voice traffic, a trunk link, router-on-a-stick inter-VLAN routing, DHCP (including the special **option 150** that tells IP phones where to fetch their firmware), and a full Cisco **CME (Call Manager Express)** telephony configuration so three IP phones can register and call each other.

| | |
|---|---|
| **Lab type** | Networking / VoIP configuration (Cisco Packet Tracer) |
| **Switch** | Cisco 2960 — `S1` |
| **Router** | Cisco 2811 — `R1` (also acts as CME + DHCP + TFTP server) |
| **Endpoints** | 3× Cisco 7960 IP Phones, each with a PC daisy-chained through it |
| **Domain name** | `tri.com` |
| **Goal** | Fully segmented, routed, DHCP-assigned network with working internal calls |

---

## `0x01` — Topology

[![Network topology](assets/topology.svg)](assets/topology.svg)

🔵 blue = trunk / voice-data traffic &nbsp;·&nbsp; 🟠 amber = router / telephony-service control plane &nbsp;·&nbsp; 🟢 green = switch access ports

| VLAN ID | Name | Network |
|---|---|---|
| 10 | Stagiaires | 192.168.10.0/24 |
| 50 | Voix | 192.168.50.0/24 |
| 99 | Natif/Gestion | — (native/management) |

---

## `0x02` — Build Log

### Switch (`S1`)

- [x] Created VLAN 10 (`Stagiaires`), VLAN 50 (`Voix`), VLAN 99 (`Natif/Gestion`)
- [x] Verified with `show vlan brief`
- [x] `Fa0/1` configured as **trunk**, native VLAN set to 99
- [x] `Fa0/2-4` configured as **access ports**
- [x] `Fa0/2-4` assigned to **data VLAN 10**
- [x] `Fa0/2-4` assigned to **voice VLAN 50** via `switchport voice vlan 50`

### Router (`R1` — Cisco 2811)

- [x] `Fa0/0` enabled (`no shutdown`)
- [x] Sub-interfaces created for router-on-a-stick:
  - `Fa0/0.10` → `802.1Q` tag 10 → `192.168.10.1/24`
  - `Fa0/0.50` → `802.1Q` tag 50 → `192.168.50.1/24`
  - `Fa0/0.99` → `802.1Q` tag 99 **native**
- [x] DHCP pools configured for both VLANs (gateway, DNS `8.8.8.8`, domain `tri.com`)
- [x] Excluded addresses `.1–.10` reserved on each pool
- [x] **Option 150** set on the `Voix` pool → points IP phones to `192.168.50.1` as TFTP source

### Telephony Service (CME)

- [x] `telephony-service` enabled: `max-dn 3`, `max-ephones 3`
- [x] `ip source-address 192.168.50.1 port 2000`
- [x] Three `ephone-dn` directory numbers created: `1010`, `1020`, `1030`
- [x] Three `ephone` entries bound by MAC address, each mapped to `button 1:N`
- [x] Verified phones received their extension (auto-assign alternative: `telephony-service` → `auto assign 1 to 3`)

### Verification

- [x] All three IP phones show a registered extension on screen
- [x] Test call placed between Phone 0 and Phone 2 — **Connected**
- [x] PC-to-PC connectivity confirmed across VLAN 10 via the router

---

## `0x03` — Key Commands Reference

```
! VLAN creation
vlan 10
 name Stagiaires
vlan 50
 name Voix
vlan 99
 name Natif/Gestion

! Trunk + native VLAN
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99

! Access + voice VLAN on endpoint ports
interface range FastEthernet0/2-4
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 50

! Router-on-a-stick
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface FastEthernet0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
interface FastEthernet0/0.99
 encapsulation dot1Q 99 native

! DHCP + TFTP option for phones
ip dhcp pool Voix
 network 192.168.50.0 255.255.255.0
 default-router 192.168.50.1
 option 150 ip 192.168.50.1

! CME core
telephony-service
 max-dn 3
 max-ephones 3
 ip source-address 192.168.50.1 port 2000

ephone-dn 1
 number 1010
```

---

## `0x04` — Repo Structure

```
voip-vlan-cme-lab/
├── README.md
├── assets/                 ← banner.svg, topology.svg
├── configs/                 ← S1-running-config.txt, R1-running-config.txt
├── packet-tracer/           ← .pkt file
└── screenshots/              ← phone registration, call test, show vlan brief
```

---

📞 Cisco Packet Tracer training lab · fictional domain `tri.com` · for learning purposes only
Maintained by **A-straya**
