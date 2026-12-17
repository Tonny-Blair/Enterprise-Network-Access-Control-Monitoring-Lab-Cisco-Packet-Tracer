<p align="center">
  <img src="assets/banner.png" alt="Enterprise Network Access Control and Monitoring Lab" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge" alt="Cisco Packet Tracer">
  <img src="https://img.shields.io/badge/AAA-RADIUS-2ea44f?style=for-the-badge" alt="RADIUS">
  <img src="https://img.shields.io/badge/802.1X-Enabled-8957e5?style=for-the-badge" alt="802.1X">
  <img src="https://img.shields.io/badge/NetFlow-v9-f0883e?style=for-the-badge" alt="NetFlow">
</p>

<p align="center">
  A hands-on Cisco Packet Tracer lab that combines <b>RADIUS</b>, <b>802.1X</b>, a <b>wireless controller</b>, <b>port mirroring</b> and <b>live network monitoring</b> in a single, fully verified topology.
</p>

<p align="center">
  <a href="#at-a-glance">At a glance</a> &middot;
  <a href="#features">Features</a> &middot;
  <a href="#topology">Topology</a> &middot;
  <a href="#configuration">Configuration</a> &middot;
  <a href="#proof-of-work">Proof of work</a> &middot;
  <a href="#build-order">Build order</a> &middot;
  <a href="#troubleshooting">Troubleshooting</a> &middot;
  <a href="#repository-structure">Structure</a>
</p>

## At a glance

<table align="center">
  <tr>
    <td align="center" width="25%"><h3>5</h3>enterprise features</td>
    <td align="center" width="25%"><h3>9</h3>network devices</td>
    <td align="center" width="25%"><h3>2</h3>subnets</td>
    <td align="center" width="25%"><h3>100%</h3>hosts and devices healthy</td>
  </tr>
</table>

## Features

| | Feature | What it does in this lab | Proof |
|:-:|---------|--------------------------|-------|
| 🔐 | **RADIUS (AAA)** | One server holds clients and users; devices authenticate against it | [Fig. 02](images/02-server-aaa-radius.png) |
| 🛂 | **802.1X** | PC0 stays blocked on `Fa0/1` until it authenticates | [Fig. 03](images/03-pc0-8021x-dhcp.png) |
| 📡 | **WLC + Lightweight AP** | Central Wi-Fi management, SSID `Corp-WiFi` | [Fig. 05](images/05-wlc-summary.png) |
| 🔍 | **Port mirroring (SPAN)** | `Gi0/1` traffic copied to `Fa0/24` for the sniffer | [Fig. 06](images/06-sniffer-span-radius.png) |
| 📊 | **Monitoring** | NetFlow, Syslog, SNMP and the Network Controller dashboard | [Fig. 07](images/07-netflow-collector.png), [Fig. 08](images/08-network-controller-dashboard.png) |

## Topology

<p align="center">
  <img src="assets/topology-diagram.png" alt="Clean topology diagram" width="100%">
</p>

<details>
<summary><b>Show the original Packet Tracer screenshot</b></summary>
<br>
<a href="images/01-network-topology.png"><img src="images/01-network-topology.png" alt="Packet Tracer workspace" width="100%"></a>
</details>

<details>
<summary><b>Devices and addressing</b></summary>
<br>

| Device | Interface | Address | Role |
|--------|-----------|---------|------|
| R1 (2911) | Gi0/0 | `192.168.10.1/24` | LAN gateway, DHCP relay, NetFlow exporter |
| R1 (2911) | Gi0/1 | `10.10.10.1/24` | Server-side gateway |
| Server0 | Fa0 | `10.10.10.10/24` | RADIUS, DHCP, Syslog, HTTP |
| SW1 (2960-24TT) | Vlan1 | `192.168.10.2/24` | 802.1X authenticator, SPAN source |
| WLC-2504 | Management | `192.168.10.5/24` | Wireless controller (`WLC1`) |
| PT-Controller0 | Gig0 | `192.168.10.6/24` | Network health dashboard |
| PC0 | Fa0 | DHCP | 802.1X supplicant, management host |
| Laptop0 | Wireless0 | DHCP | Wi-Fi client on `Corp-WiFi` |
| LAP-PT | Gig0 | DHCP | Lightweight AP (CAPWAP) |
| Sniffer0 | Port0 | none | SPAN destination |

</details>

<details>
<summary><b>Switch port map</b></summary>
<br>

| SW1 port | Connected to | Purpose |
|----------|--------------|---------|
| Gi0/1 | R1 Gi0/0 | Uplink and **SPAN source** |
| Fa0/1 | PC0 | **802.1X** (`port-control auto`) |
| Fa0/2 | WLC-2504 | Access port |
| Fa0/3 | LAP-PT | Access port |
| Fa0/4 | PT-Controller0 | Access port |
| Fa0/24 | Sniffer0 | **SPAN destination** |

</details>

## Configuration

<details>
<summary><b>Server0 services</b></summary>
<br>

| Service | Settings |
|---------|----------|
| DHCP | Pool `LAN-POOL`: gateway `192.168.10.1`, start `192.168.10.50`, mask `255.255.255.0`, WLC address `192.168.10.5` |
| AAA (RADIUS) | On, port `1812`. Clients `R1`, `R1-ServerSide`, `SW1`, key `Cisco123`. Users `admin`, `user1` |
| Syslog | On |
| HTTP | On |

</details>

<details>
<summary><b>Router R1</b></summary>

```
hostname R1
ip domain-name lab.local
crypto key generate rsa            ! enter 1024 at the prompt
username admin secret admin123
enable secret admin123
aaa new-model
aaa authentication login default local

interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 10.10.10.10
 ip flow ingress
 ip flow egress
 no shutdown
interface GigabitEthernet0/1
 ip address 10.10.10.1 255.255.255.0
 ip flow ingress
 ip flow egress
 no shutdown

ip flow-export destination <collector-IP> 9996
ip flow-export version 9
snmp-server community public RO
logging 10.10.10.10
logging trap 6

line vty 0 4
 transport input ssh
```

</details>

<details>
<summary><b>Switch SW1</b></summary>

```
hostname SW1
interface vlan 1
 ip address 192.168.10.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.10.1

aaa new-model
radius-server host 10.10.10.10 auth-port 1812 key Cisco123
aaa authentication dot1x default group radius
dot1x system-auth-control

interface FastEthernet0/1
 switchport mode access
 authentication port-control auto
 dot1x pae authenticator
 spanning-tree portfast

interface range FastEthernet0/2 - 3
 switchport mode access
 spanning-tree portfast

monitor session 1 source interface GigabitEthernet0/1 both
monitor session 1 destination interface FastEthernet0/24
```

</details>

## Proof of work

<table>
  <tr>
    <td width="50%"><a href="images/02-server-aaa-radius.png"><img src="images/02-server-aaa-radius.png" alt="Server AAA" width="100%"></a><br><sub><b>RADIUS server</b>: clients and users</sub></td>
    <td width="50%"><a href="images/03-pc0-8021x-dhcp.png"><img src="images/03-pc0-8021x-dhcp.png" alt="PC0 802.1X" width="100%"></a><br><sub><b>802.1X</b>: supplicant gets a DHCP address</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="images/05-wlc-summary.png"><img src="images/05-wlc-summary.png" alt="WLC summary" width="100%"></a><br><sub><b>WLC</b>: controller summary</sub></td>
    <td width="50%"><a href="images/06-sniffer-span-radius.png"><img src="images/06-sniffer-span-radius.png" alt="Sniffer capture" width="100%"></a><br><sub><b>SPAN</b>: mirrored RADIUS request to UDP 1812</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="images/07-netflow-collector.png"><img src="images/07-netflow-collector.png" alt="NetFlow collector" width="100%"></a><br><sub><b>NetFlow</b>: live traffic breakdown</sub></td>
    <td width="50%"><a href="images/08-network-controller-dashboard.png"><img src="images/08-network-controller-dashboard.png" alt="Controller dashboard" width="100%"></a><br><sub><b>Controller</b>: 100% hosts reachable, 100% devices managed</sub></td>
  </tr>
</table>

<p align="center"><a href="images/04-ssh-to-router.png"><img src="images/04-ssh-to-router.png" alt="SSH to R1" width="80%"></a><br><sub><b>SSH</b>: admin login from PC0 to R1</sub></p>

## Build order

1. **Server0**: static `10.10.10.10/24`, DHCP pool, AAA clients and users on port `1812`, Syslog on.
2. **R1**: interface addresses, DHCP relay, NetFlow export, SSH with local AAA.
3. **SW1**: Vlan1, RADIUS server, 802.1X on `Fa0/1`, SPAN session.
4. **PC0**: enable 802.1X (MD5, `user1`), request DHCP.
5. **WLC and AP**: power the AP, finish the WLC wizard, create `Corp-WiFi`.
6. **Laptop0**: install the WPC300N module and join `Corp-WiFi`.
7. **Monitoring**: enable the NetFlow Collector, open Sniffer0, bring up the Network Controller.

## Troubleshooting

<details>
<summary><b>Problems hit and how they were fixed</b></summary>
<br>

| Problem | Cause | Fix |
|---------|-------|-----|
| PC0 DHCP failed | RADIUS port `1645` on the server vs `1812` on devices; 802.1X unchecked on PC0 | Set port to `1812`, enable 802.1X, re-request DHCP |
| Fa0/1 stayed orange | Port held in 802.1X unauthorized state | Fixed the port mismatch, forced a new handshake |
| No Wi-Fi | AP unpowered, WLC wizard unfinished, laptop adapter off | Powered AP, finished wizard and WLAN, enabled Wireless0 |
| R1 commands rejected | Packet Tracer 2911 lacks `acct-port`, `logging trap informational` (use `6`), `snmp-server host`, `enable traps` | Use the supported syntax shown above |
| R1 RADIUS SSH invalid | R1 sources RADIUS from `10.10.10.1`; the 2911 never emitted RADIUS packets here | Added `10.10.10.1` as a client, then used local AAA for R1 SSH |
| NetFlow collector empty | Export destination did not match the collector's DHCP address | Match `ip flow-export destination` to the collector IP, generate completed flows |
| Sniffer saw little | Server0 connects straight to R1, bypassing SW1 | SPAN on SW1 Gi0/1 captures LAN-side flows |
| `show dot1x`, `test aaa`, `debug radius` rejected | Not implemented in Packet Tracer | Verify with `show running-config`, Simulation mode and the sniffer |

</details>

> **Limitations:** RADIUS is proven for SW1 (802.1X). R1 SSH uses local accounts because the Packet Tracer 2911 sent no RADIUS packets. All credentials are for simulation only.

## Repository structure

```
Enterprise-Network-Access-Control-Monitoring-Lab-Cisco-Packet-Tracer/
├── README.md
├── assets/
│   ├── banner.png
│   └── topology-diagram.png
└── images/
    ├── 01-network-topology.png
    ├── 02-server-aaa-radius.png
    ├── 03-pc0-8021x-dhcp.png
    ├── 04-ssh-to-router.png
    ├── 05-wlc-summary.png
    ├── 06-sniffer-span-radius.png
    ├── 07-netflow-collector.png
    └── 08-network-controller-dashboard.png
```
