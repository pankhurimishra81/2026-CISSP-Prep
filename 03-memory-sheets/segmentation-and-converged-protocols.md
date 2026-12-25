# Segmentation and converged protocols (D4)

Outline references: 4.1 logical segmentation, physical segmentation, micro-segmentation, converged protocols.

## Segmentation types

| Type | Layer / how | Strengths | Weaknesses | Use when | Attacks | Countermeasures |
| --- | --- | --- | --- | --- | --- | --- |
| **Air gap** (physical) | No network connection at all | Strongest isolation | Costly, awkward data transfer; USB becomes the path | Classified systems, critical ICS/safety systems | USB-borne malware (Stuxnet), insider, emanations | Media controls, device control, scanning kiosks, TEMPEST |
| **Physical segmentation** | Separate switches, cabling, hardware | No shared fabric to misconfigure | Expensive, inflexible | High-security zones, OT vs IT | Physical tapping, insider | Locked closets, cable protection, fibre |
| **Out-of-band management** | Separate network for device admin | Admin traffic isolated from production; works during outages | Extra network to secure | Router/switch/server management | Compromised management network = full control | Jump host, MFA, ACLs, logging |
| **Subnets + router ACLs** | Layer 3 boundaries, ACLs between them | Simple, controls traffic between subnets | ACLs are stateless; rule sprawl | Basic separation by department/function | IP spoofing, misconfigured rules | Stateful firewall, anti-spoofing (uRPF), rule reviews |
| **VLAN** | Layer 2 logical separation on shared switches (802.1Q tags) | Cheap, flexible, reduces broadcast domains | **No encryption**; only as good as switch config; inter-VLAN needs routing | Separating departments, voice, guest, IoT on one switch fabric | **VLAN hopping** (switch spoofing, double tagging), MAC flooding, ARP spoofing | Disable DTP/auto-trunking, unused native VLAN, prune trunks, port security, DAI, DHCP snooping, ACLs between VLANs |
| **DMZ / screened subnet** | Zone between two firewalls (or 3-legged firewall) | Public services isolated from internal network | Compromised DMZ host can pivot if rules are loose | Web, mail, DNS, partner APIs | Pivoting into internal network, web app attacks | Deny DMZ→internal by default, WAF, hardening, reverse proxy |
| **VPN** | Encrypted tunnel (IPsec, TLS) over untrusted networks | Confidentiality + integrity over the internet | Site-to-site VPN gives **network-level routes** (broad access); endpoint risk | Remote access, branch-to-HQ, IoT-to-cloud | Stolen credentials, split tunnelling abuse, unpatched VPN gateways | MFA, full tunnel, posture checks, patching, least-privilege routes |
| **VRF** (virtual routing and forwarding) | Multiple separate routing tables on one router | Overlapping address spaces, tenant separation | Complexity; still shared hardware | Service providers, multi-tenant networks | Route leaking misconfiguration | Route filtering, config audits |
| **Virtual domains** (firewall contexts) | One firewall split into independent virtual firewalls | Tenant/department isolation, separate admins | Shared hardware limits | MSSPs, large enterprises | Admin context compromise | Separate admin accounts, RBAC |
| **Micro-segmentation** | Policy per workload (distributed firewalls, overlays like VXLAN, host agents) | Stops **east-west** lateral movement; fine-grained; follows workloads | Complex policy design; visibility needed first | Data centres, cloud, zero trust | Lateral movement, ransomware spread | Default deny between workloads, identity-based rules, continuous monitoring |
| **SDN segmentation** | Central controller programs policy (control plane separated from data plane) | Fast, consistent, automated changes | Controller = high-value target / single point of failure | Large dynamic networks, SD-WAN | Controller compromise, API abuse | Harden + replicate controller, secure northbound/southbound APIs |
| **NAC-based dynamic segmentation** | 802.1X / posture check assigns device to a VLAN or role | Untrusted/non-compliant devices quarantined automatically | Agent/compatibility issues | BYOD, guest, IoT onboarding | MAC spoofing (MAB bypass), rogue devices | 802.1X with certificates (EAP-TLS), profiling |
| **Cloud VPC + security groups / NACLs** | Isolated virtual network in public cloud | Per-tenant isolation, granular rules | Misconfiguration is the main risk (shared responsibility) | Any cloud workload | Open security groups, exposed storage | Least-privilege rules, CSPM, infrastructure as code reviews |

**Exam reminders**

- VLANs **separate**; they don't **encrypt** or **authenticate**. Need ACLs/firewall between VLANs, 802.1X for authentication, encryption for confidentiality.
- **North-south** traffic (in/out of the data centre) → perimeter firewall. **East-west** (server to server) → micro-segmentation.
- Primary benefit of any segmentation: **limits the scope (blast radius) of a breach**.
- Partner access to one service: **DMZ API + mutual TLS**, not a site-to-site VPN.

## Converged protocols

Converged protocols carry storage, voice or specialised traffic over standard IP/Ethernet networks.

| Protocol | What it carries / runs over | Routable over WAN/cloud? | Strengths | Weaknesses | Use when | Attacks | Countermeasures |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Fibre Channel (FC)** | Block storage on a dedicated fibre SAN | ❌ | Very fast, lossless, isolated network | Expensive, specialist skills, short distance | High-performance data centre storage | WWN spoofing, zoning misconfiguration | Zoning, LUN masking, port binding, physical security |
| **FCoE** | FC frames inside Ethernet frames (**Layer 2**) | ❌ Not routable (needs lossless Ethernet, DCB) | Converges LAN + SAN on one fabric, fewer cables | Stays inside one data centre; inherits Ethernet risks | Data centre consolidation | VLAN hopping, MAC spoofing, sniffing on shared Ethernet | Dedicated VLANs, FIP snooping, zoning, port security |
| **FCIP** | Tunnels FC between SAN islands over IP | Point-to-point between SANs | Extends existing FC SANs across distance | Only links SANs; not general host access | Replication between data centres | Interception of tunnel traffic | IPsec on the tunnel, dedicated links |
| **iFCP** (legacy) | Gateway-to-gateway FC over IP | ✅ | Connects FC devices over IP | Largely obsolete | Legacy environments only | Interception | IPsec |
| **iSCSI** | SCSI block commands over **TCP/IP** (port 3260) | ✅ | Cheap, uses standard Ethernet/IP, any distance, cloud-friendly | Sensitive to latency; **no encryption by default** | Distributed offices, cloud/hybrid storage, smaller budgets | Sniffing, spoofing initiator/target, MITM, unauthorised LUN access | **Mutual CHAP**, **IPsec**, dedicated storage VLAN, LUN masking |
| **InfiniBand over Ethernet (RoCE)** | RDMA (direct memory access between servers) over Ethernet | RoCEv2 is IP-routable | Very low latency, high throughput for HPC/AI clusters | Limited native security; RDMA bypasses OS controls | HPC, AI training clusters, low-latency storage | Memory access abuse, traffic sniffing | Isolated networks, partitioning, access control on RDMA endpoints |
| **Compute Express Link (CXL)** | High-speed CPU-to-memory/accelerator interconnect (over PCIe) | ❌ Inside/near the server | Memory pooling and sharing, low latency | New; shared memory across devices raises isolation concerns | Data centre servers, memory expansion | Memory snooping, malicious devices on the bus | CXL integrity and data encryption (IDE), trusted device authentication |
| **VoIP (SIP + RTP)** | Voice/video over IP (SIP signalling 5060/5061, RTP media) | ✅ | Cheap, flexible, converges voice with data | Sensitive to latency/jitter; many attack types | Business telephony, conferencing | Eavesdropping, **toll fraud**, **vishing**, SPIT (VoIP spam), caller ID spoofing, DoS | **SRTP** (media), **SIP over TLS** (signalling), separate voice VLAN, SBC (session border controller), QoS |
| **MPLS** | Label switching across a provider network | ✅ (within provider) | Traffic separation, QoS, predictable performance | **No encryption by default**; trust in provider | WAN connectivity between sites | Provider-side interception, misrouting | IPsec over MPLS for sensitive data |

**Exam reminders**

- **Long distance / cloud / standard IP** → **iSCSI** (secure with mutual CHAP + IPsec).
- **FCoE = Layer 2**, so it can't cross routers. FC and FCoE stay in the data centre; **FCIP** bridges SAN islands.
- iSCSI authentication = **CHAP**; FC access control = **zoning** (switch) + **LUN masking** (array).
- VoIP: **SRTP for voice, TLS for SIP**; toll fraud and vishing are the classic VoIP attacks.
- MPLS separates traffic but doesn't encrypt it: add **IPsec** if confidentiality is required.

## Which one when

| Scenario | Pick |
| --- | --- |
| Isolate departments on the same switches cheaply | VLANs + ACLs between them |
| Stop ransomware spreading server to server | Micro-segmentation |
| Public web servers must not reach internal network | DMZ / screened subnet |
| Classified or safety-critical system, no network exposure | Air gap |
| Quarantine non-compliant laptops automatically | NAC with dynamic VLAN assignment |
| Block storage between offices and cloud | iSCSI with mutual CHAP + IPsec |
| Converge LAN and SAN inside one data centre | FCoE |
| Replicate between two FC SANs in different cities | FCIP |
| Lowest-latency AI/HPC cluster networking | InfiniBand / RoCE |
| Secure business phone calls | SRTP + SIP over TLS, voice VLAN, SBC |
| Confidential traffic over a provider MPLS WAN | IPsec over MPLS |
