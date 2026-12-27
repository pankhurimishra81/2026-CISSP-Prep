# Network types and protocols: which one where

Two maps: (1) network type → protocol, (2) authentication/AAA protocol → job.
Fuller strengths/weaknesses for segmentation and converged protocols are in
[segmentation-and-converged-protocols.md](segmentation-and-converged-protocols.md).

## 1. Network type → protocol

| Network type | Protocol / tech | Range and traits | Key security points | Hook |
| --- | --- | --- | --- | --- |
| PAN, short range | Bluetooth / BLE | ~10 m; phones, wearables | Bluesnarfing (steal data), bluejacking (spam), bluebugging (control); turn off discoverable mode | Blue = near you |
| | NFC | ~4 cm; tap to pay | Eavesdropping and relay at close range; needs proximity | Near = touch |
| | RFID | cm to metres; tags and badges | Badge cloning, skimming; shielded sleeves | Tags on things |
| IoT, home/building mesh | Zigbee (IEEE 802.15.4) | Low power, mesh, ~10–100 m | AES-128, but weak key handling (default keys) | Zigbee = zero-power mesh |
| | Z-Wave | Low power, mesh, smart home | AES with S2 framework; avoid legacy S0 | Z-Wave = home automation |
| IoT, long range (LPWAN) | LoRaWAN | Kilometres, tiny data, battery lasts years | Key management, replay; AES-128 | **Lo**ng **Ra**nge |
| | NB-IoT / LTE-M | Cellular IoT (meters, trackers) | SIM-based authentication | Cellular for things |
| | Sigfox | Very long range, very low data | Limited built-in security | Tiny messages, far away |
| WLAN | Wi-Fi (802.11) | ~50–100 m | WPA3 (SAE); WPA3-Enterprise + 802.1X; evil twin, deauth attacks | Wi-Fi = local wireless |
| Cellular / mobile | 4G LTE / 5G | Kilometres; carriers | 5G conceals the SUPI as a SUCI against IMSI catchers; downgrade-to-2G attacks | G = generation |
| Satellite | GEO / LEO | Global; high latency (GEO) | Wide-area interception; encrypt with VPN/IPsec | Far = slow + encrypt |
| Wired LAN | Ethernet (802.3) | 100 m on copper | Port security, 802.1X, VLANs | 802.3 = wired |
| Network access control | 802.1X + EAP + RADIUS | Wired or wireless | EAP-TLS is strongest (certificates) | Port gatekeeper |
| WAN | MPLS | Carrier label switching | Logical separation but **no encryption**; add IPsec | Labels ≠ crypto |
| | SD-WAN | Overlay on internet/MPLS | Protect the central controller | Software-run WAN |
| ICS / OT | Modbus | Old serial/TCP; PLCs | No authentication or encryption; segment it | Modbus = no auth |
| | DNP3 | Utilities (power, water); multilayer | Secure Authentication v5; covert-channel risk | DNP3 = utilities |
| | BACnet | Building automation (HVAC, lights) | Weak auth; isolate the building network | **B**uilding **AC**net |
| | CAN bus | Vehicles, machinery | No authentication; physical access = control | Cars talk CAN |
| Voice / video | SIP (signalling), RTP/SRTP (media), H.323 | IP telephony | SIPS (TLS) for signalling + SRTP for media; toll fraud, vishing, SPIT | SIP sets up, SRTP carries |
| Data centre / HPC fabric | InfiniBand (IB) | Native high-speed, ultra-low-latency fabric with its own switches; supercomputers, AI clusters | RDMA bypasses the OS, so host controls don't see it; isolate with partitions (P_Keys), physical security, keep it off general networks | IB = the supercomputer's private highway |
| | RoCE (InfiniBand over Ethernet) | RDMA carried over Ethernet; same low latency on standard switches (named in the 2024 outline) | RDMA bypasses OS controls; segment on dedicated VLANs/fabric, no route to user networks | RoCE = IB riding Ethernet |
| Inside the server | CXL (Compute Express Link) | Runs over PCIe; shares and pools memory between CPUs, GPUs and accelerators (new in the 2024 outline) | Memory snooping or tampering between devices; use CXL IDE (integrity and data encryption) and device authentication | CXL = memory sharing inside the box |
| Storage | iSCSI / FCoE / FCIP | iSCSI and FCIP are routable over IP; FCoE stays in the data centre | iSCSI: mutual CHAP + IPsec; FCIP: IPsec on the tunnel; FCoE: zoning, VLANs | FCoE stays home, FCIP travels |

### Fast exam reads

| Stem says… | Answer |
| --- | --- |
| Smart building, low-power **mesh** sensors | Zigbee (Z-Wave for homes) |
| Meters across a **city**, battery lasts years | LoRaWAN / NB-IoT |
| Tap to pay | NFC |
| Badge cloning | RFID |
| Power grid / water utility | DNP3 |
| PLC on the factory floor | Modbus |
| HVAC / lighting control | BACnet |
| Remote site, **high latency** | Satellite (GEO) |
| Carrier WAN, sensitive traffic | MPLS **+ IPsec** |
| AI/HPC cluster, lowest latency between servers | InfiniBand, or RoCE if it must run on Ethernet |
| Direct memory access that bypasses the OS | RDMA (InfiniBand / RoCE) |
| CPUs and accelerators sharing memory inside a server | CXL |
| Block storage to a site 500 km away over IP | FCIP (or iSCSI), not FCoE |

## 2. Authentication / AAA protocols: pick the door first

| Door (what the person is getting into) | Protocol | Clue words |
| --- | --- | --- |
| **Network** (users going *through* a device) | RADIUS | Wi-Fi, 802.1X, VPN, remote users, UDP, encrypts password only |
| **Device admin** (admins going *into* a device) | TACACS+ | Routers/switches, per-command authorisation, full encryption, TCP 49, separates AAA |
| **Office domain** | Kerberos | Domain, tickets, TGT, KDC, time sync (~5 min), on-premises Windows SSO |
| **Web/cloud app, enterprise SSO** | SAML | Assertion, XML, IdP → SP, federation with SaaS |
| **Web/cloud app, app acting for you** | OAuth 2.0 | "Allow this app to access your…", delegated, scopes, access token, no password shared |
| **Web/cloud app, who is the user** | OpenID Connect | Identity, "Sign in with…", ID token (JWT), mobile/SPA, authentication on top of OAuth |

### One story to remember all six

1. Connect to office Wi-Fi → **RADIUS** checks you at the network door.
2. Log in to Windows → **Kerberos** gives you a wristband (TGT) for every room.
3. Open Workday → the IdP vouches for you with a **SAML** letter of introduction.
4. Let a printing app read your cloud photos → **OAuth** gives it a valet key.
5. "Sign in with Google" on a new app → **OIDC** adds an ID card (ID token).
6. The engineer configures the core router → **TACACS+** checks every command.

### Look-alike pairs

| Pair | The one difference |
| --- | --- |
| RADIUS vs TACACS+ | Users **onto the network** vs admins **onto devices**. RADIUS encrypts the password only; TACACS+ encrypts everything |
| OAuth vs OIDC | OAuth = what the app may **do** (authorisation). OIDC = **who** you are (authentication) |
| SAML vs OIDC | Both do web SSO. SAML = XML, enterprise browsers. OIDC = JSON/JWT, modern and mobile |
| Kerberos vs SAML | Kerberos = inside **your own domain** (tickets). SAML = **across organisations** and SaaS (assertions) |

### Traps

- "Authentication" alone doesn't pick a protocol. Look for the **object** being protected: network, device, domain or web app.
- "Without sharing your password" with a third-party website → always **OAuth**.
- Through vs into: *RADIUS lets users pass; TACACS+ watches admins tinker.*
