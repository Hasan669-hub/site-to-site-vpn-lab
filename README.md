
# Site-to-Site VPN Lab — GRE, then IPsec

A focused Cisco IOS lab built in **pnetlab** that shows, with packet captures, what a GRE tunnel gives you (connectivity) and what it does not (confidentiality). IPsec is then added to the same tunnel, and the two captures are compared side by side.

## 🎯 Lab Objective

Connect two sites across a simulated internet that has no route to either LAN. First build a plain GRE tunnel, then protect that same tunnel with IPsec, and prove the difference in Wireshark.

## 🖧 Topology

![Topology Diagram](topology/topology.png)

| Node | Role |
|---|---|
| **R1** | HQ router, tunnel endpoint |
| **ISP** | Simulated internet. Knows only the two transit links, with no route to either LAN |
| **R2** | Branch router, tunnel endpoint |
| **PC4** | HQ host (192.168.10.10) |
| **PC5** | Branch host (192.168.20.10) |

## 📋 IP Plan

| Link | Subnet | Addresses |
|---|---|---|
| R1 ↔ ISP | 10.0.0.0/30 | R1 .1, ISP .2 |
| ISP ↔ R2 | 10.0.0.4/30 | ISP .5, R2 .6 |
| HQ LAN | 192.168.10.0/24 | R1 .1, PC4 .10 |
| Branch LAN | 192.168.20.0/24 | R2 .1, PC5 .10 |
| Tunnel0 | 172.16.0.0/30 | R1 .1, R2 .2 |

Each router has a default route toward the ISP, plus a static route to the remote LAN through the tunnel. The ISP has no knowledge of either LAN or the tunnel network, which is exactly why a tunnel is needed.

## ⚙️ How It Was Built

1. **Underlay first.** IP addressing and default routes only. Verified R1 can reach R2's outside address through the ISP, and that PC5 cannot reach PC4 yet.
2. **Phase 1: GRE tunnel.** `Tunnel0` between the two outside addresses, with static routes to the remote LAN through the tunnel. Captured the traffic on the R1–ISP link.
3. **Phase 2: IPsec on the same tunnel.** IKE phase 1 with a pre-shared key, an ESP transform set (AES-256 with SHA-256 HMAC) in **transport mode**, applied to the tunnel with an IPsec profile (`tunnel protection ipsec profile`). Captured the same traffic again.

Transport mode is enough here because GRE already supplies the outer IP header between the two endpoints, so IPsec protects the GRE packet without adding a second IP header.

## 🔍 Key Findings

1. **Without the tunnel, the LANs cannot reach each other.** PC5's pings to PC4 time out, even though the underlay itself is healthy (R1 reaches R2's outside address 5/5).
2. **GRE provides connectivity, not confidentiality.** The capture on the R1–ISP link shows the outer header (10.0.0.1 → 10.0.0.6, protocol GRE) and, inside it, the inner packet (192.168.10.10 → 192.168.20.10) with ICMP echo requests and replies fully readable, down to the payload bytes.
3. **IPsec negotiated successfully.** `show crypto isakmp sa` shows `QM_IDLE`, and `show crypto ipsec sa` shows an AES-256 / SHA-256 HMAC transform in transport mode with active inbound and outbound SAs. At that moment the counters read 10 packets encapsulated and 10 decapsulated.
4. **The same traffic is no longer readable.** With IPsec active, the capture shows ESP between 10.0.0.1 and 10.0.0.6 (80 of 95 captured packets match the `esp` filter). The `gre` filter returns **zero packets**, and no inner ICMP or 192.168.x.x addresses are visible anywhere.
5. **The captures belong to this tunnel.** The two SPIs in the ESP capture match the SPIs listed by `show crypto ipsec sa` on R1.

## 📸 Screenshots

| Screenshot | Shows |
|---|---|
| [01-before-tunnel-ping-timeout.png](screenshots/01-before-tunnel-ping-timeout.png) | PC5 pinging PC4 before the tunnel: timeouts |
| [02-underlay-r1-ping-r2.png](screenshots/02-underlay-r1-ping-r2.png) | Underlay check: R1 reaches R2's outside address through the ISP |
| [03-gre-wireshark-outer-ip.png](screenshots/03-gre-wireshark-outer-ip.png) | GRE capture: outer IP header, protocol GRE |
| [04-gre-wireshark-inner-ip.png](screenshots/04-gre-wireshark-inner-ip.png) | GRE capture: inner packet with readable ICMP |
| [05-gre-wireshark-filter-gre.png](screenshots/05-gre-wireshark-filter-gre.png) | `gre` filter: readable ICMP echo requests and replies |
| [06-ipsec-isakmp-sa-qm-idle.png](screenshots/06-ipsec-isakmp-sa-qm-idle.png) | `show crypto isakmp sa`: QM_IDLE |
| [07-ipsec-sa-counters.png](screenshots/07-ipsec-sa-counters.png) | `show crypto ipsec sa`: transform, SPIs, packet counters |
| [08-ipsec-ping-success.png](screenshots/08-ipsec-ping-success.png) | PC5 reaching PC4 with IPsec active |
| [09-esp-wireshark-filter-esp.png](screenshots/09-esp-wireshark-filter-esp.png) | `esp` filter: only ESP between the two endpoints |
| [10-esp-wireshark-filter-gre-empty.png](screenshots/10-esp-wireshark-filter-gre-empty.png) | `gre` filter on the IPsec capture: zero packets |
| [11-esp-wireshark-unfiltered.png](screenshots/11-esp-wireshark-unfiltered.png) | Full IPsec capture: ESP plus ISAKMP informational messages |

## 🧪 Packet Captures

Both captures were taken on the R1–ISP link, which is what the ISP sees on the wire. They contain only lab traffic.

| File | Open it with | What you'll see |
|---|---|---|
| [gre-plaintext.pcap](captures/gre-plaintext.pcap) | Wireshark, filter `gre` or `icmp` | Readable ICMP inside GRE |
| [ipsec-esp-encrypted.pcap](captures/ipsec-esp-encrypted.pcap) | Wireshark, filter `esp` or `isakmp` | Only ESP and ISAKMP, nothing readable |

## 📁 Configs

- [R1-config.txt](configs/R1-config.txt)
- [R2-config.txt](configs/R2-config.txt)
- [ISP-config.txt](configs/ISP-config.txt)

> The pre-shared key in these configs is a throwaway value for this lab only. Never reuse it anywhere real.

## 🧰 Tools Used

- pnetlab (Cisco IOL routers)
- SecureCRT for console access
- tcpdump on the pnetlab server to capture, Wireshark to analyze
- VPCS for end-host simulation

## 📚 What I'd Explore Next

- OSPF over the tunnel instead of static routes
- IKEv2 with a virtual tunnel interface (VTI) instead of GRE with a crypto profile
- Certificate-based authentication instead of a pre-shared key
- Scaling to multiple branches with DMVPN

---

*Built as a self-study lab to see, in actual packets, the difference between tunneling and encrypting.*
