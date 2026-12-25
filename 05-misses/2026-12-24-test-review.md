# 24 Dec practice test review

Score **96/140 = 69%** (≈71% weighted to exam domains). 44 misses, logged in the tracker rows 294–337.

| Domain | Score | Misses |
| --- | --- | --- |
| D2 | 9/9 (100%) | 0 |
| D6 | 12/13 (92%) | 1 |
| D8 | 9/12 (75%) | 3 |
| D3 | 21/29 (72%) | 8 |
| D5 | 10/15 (67%) | 5 |
| D1 | 14/22 (64%) | 8 |
| D4 | 6/10 (60%) | 4 |
| D7 | 15/30 (50%) | 15 |

**Pattern:** most misses were reading/judgment (R), not knowledge. Biggest repeat: answering a related problem instead of the stem's exact goal (prevention vs suppression, communications vs isolation, safety vs confidentiality). Debatable answer keys are marked *(debatable)*.

## 1. Cryptography and cryptanalysis

| Q | I chose → correct | Concept | Related | Hook |
| --- | --- | --- | --- | --- |
| 22 | Key-generation complexity → **randomness of ciphertext** | Ciphertext-only attacker sees only output; strength = no patterns | Known/chosen plaintext; frequency analysis | Only ciphertext? Judge how random it looks |
| 25 | Brute force → **RNG attack** | Predictable PRNG lets attacker predict keys/nonces | CSPRNG; implementation attacks | Never roll your own RNG |
| 91 | Letter-pair frequency → **find keyword length** | Vigenère: Kasiski/Friedman for key length, then Caesar per column | Monoalphabetic vs polyalphabetic; OTP | Key length first |
| 131 | TLS → **HMAC per message** | Message-level integrity survives hops; TLS protects the pipe only | Hash vs HMAC vs signature | Each message = HMAC |

## 2. Identity and Kerberos

| Q | I chose → correct | Concept | Related | Hook |
| --- | --- | --- | --- | --- |
| 3 | Reuse email creds, nothing extra → **biometric + PIN** | Strong + usable = low-friction MFA | Passwordless, SSO + MFA | "No extra measures" fails "strong" |
| 94 | Federated → **hybrid (central oversight, local execution)** | Federation = cross-domain trust/SSO, not lifecycle governance | Centralised vs decentralised IAM | Global + diverse = hybrid |
| 106 | Dept-head email → **in-person gov ID + RBAC** | Identity proofing before provisioning | IAL levels, dynamic KBA | Prove identity, then assign role |
| 110 | Ticket distribution → **replicating the principal database** | Every KDC holds all keys; replication must be consistent and secured | KDC SPOF, time sync | Many KDCs = protect the database copies |
| 128 | Alter transaction → **capture request and gain access** | Clear-text auth request = capture + replay | MITM, session hijacking | Unencrypted login = takeover |
| 137 | Silver ticket → **pass-the-ticket** | Reuse a stolen ticket vs forge one | Golden (forged TGT), silver (forged service ticket), Kerberoasting | Reuse = pass; forge = silver/golden |

## 3. Network and storage

| Q | I chose → correct | Concept | Related | Hook |
| --- | --- | --- | --- | --- |
| 1 | FCoE → **iSCSI + mutual CHAP** | Long distance/cloud needs IP-routable storage | FC, FCoE (L2), FCIP | iSCSI goes where IP goes |
| 31 | Segmentation → **device-to-cloud VPN** | Goal is securing data in transit | Segmentation = isolation, not encryption | Secure comms = encrypt |
| 83 | Dynamic blacklist → **whitelist corporate + blacklist BYOD** | Known devices strict, unknown devices flexible | NAC posture checks | Known = allow-list |
| 139 | Microwave link → **VPN over internet** | Public infrastructure + C/I = encrypted tunnel | IPsec tunnel mode | Public network = VPN |
| 58 | DLP → **user training** | Screen-sharing leak is human behaviour | Root-cause matching | Human mistake = training |

## 4. Monitoring, forensics and incident handling

| Q | I chose → correct | Concept | Related | Hook |
| --- | --- | --- | --- | --- |
| 5 | Decrypt everything by policy → **selective decryption via appliances** | Visibility + privacy = selective TLS inspection | Bypass lists for health/banking | Selective, not total |
| 13 | IDS → **baseline + config audits** | Unseen config change = configuration management / FIM | Change management, CMDB | Baseline + audit |
| 15 | Buy firewall now → **TLS interception within privacy/legal limits** | Reports recommend controls with constraints | Report audience | No "buy X now" |
| 42 | Monitor in real time → **confirm with the executive** *(debatable)* | Verify legitimacy before acting; don't watch exfiltration | Discreet insider investigations | Verify first |
| 56 | Approved repo only → **sandbox new software** *(debatable)* | Evaluate unknown code before allowing | Allow-listing | Detonate first |
| 64 | Separate physical network → **mirror production** | Sandbox results only matter if it matches production | Test vs prod parity | Mirror prod |
| 85 | Compare with known good → **automated malicious-pattern scan** *(debatable)* | Validate integrity before restore | Hashes, signed commits | Scan + compare |
| 101 | Set password → **airplane mode / Faraday bag** | Isolate to stop remote wipe/sync; change nothing | Order of volatility, write blockers | Isolate the phone |

## 5. BCP and DR

| Q | I chose → correct | Concept | Related | Hook |
| --- | --- | --- | --- | --- |
| 32 | Manual workaround → **replacement part** *(debatable)* | Fastest return to normal operations | MTD/RTO | Fix the failed component |
| 36 | Regional plans → **unified BCP** | Simultaneous multi-region events need coordination | Local annexes | One plan, coordinated |
| 68 | Per-department coordinators → **central incident command** | Cross-department breakdown needs one command point | ICS, call trees | Central command |
| 105 | Proximity for latency → **legal/regulatory jurisdiction** | Data residency decides placement; too close = same disaster | Geographic separation | Law first |
| 138 | Financial impact → **legal & compliance requirements** *(debatable)* | Scope bounded by obligations | BIA next | Law sets scope |

## 6. Physical and safety

| Q | I chose → correct | Concept | Related | Hook |
| --- | --- | --- | --- | --- |
| 52 | Inert gas suppression → **no open flame policy** | Stem said prevention; suppression is after ignition | Fire classes, pre-action | Prevent ≠ suppress |
| 63 | Encryption → **redundant safety checks** | Life safety first for medical devices | Fail-safe design | Safety over secrecy |
| 66 | Near emergency services → **elevated construction** | Design out the threat rather than respond to it | Site selection | Elevate against flood |

## 7. Governance, legal and awareness

| Q | I chose → correct | Concept | Related | Hook |
| --- | --- | --- | --- | --- |
| 8 | Opt-out → **written authorization or IRB waiver** | HIPAA research use rules | De-identification | Opt-in or waiver |
| 14 | Performance metrics → **governance & compliance section** | Standards + audit rights belong in governance | SLA vs OLA vs MOU | Audits = governance clause |
| 23 | Privacy policy → **secure connection procedures** | Training must reduce BYOD risk | MDM, containerisation | Teach secure use |
| 30 | Real reports → **lower simulated click rate** | Simulation measures clicks directly | Reporting rate | Click rate down |
| 39 | Drop vendor → **require IR plan with notification** | Fix gaps via contract; exit last | Right to audit | Fix, don't flee |
| 71 | COSO ERM → **FAIR** | Quantitative, money-based risk | ALE, Monte Carlo | Money = FAIR |
| 84 | Limit data types → **BYOD policy + device management** | Govern the device first | MDM/UEM | Policy + MDM first |
| 92 | Annual ethics code → **mandatory conflict disclosure** | Specific risk, specific control | Ethics canons | Disclose it |
| 134 | Encrypt comms → **TAA / export licence** | ITAR export needs State Dept authorisation | EAR (dual-use) | Licence first |

## 8. Software development and assets

| Q | I chose → correct | Concept | Related | Hook |
| --- | --- | --- | --- | --- |
| 4 | CMMI → **SAMM** (2nd time) | Security + software + metrics = SAMM | BSIMM | Security + software = SAMM |
| 16 | (skipped) → **Swift** | Strong static typing, memory safe | Kotlin, Rust vs C/C++ | Never leave blank |
| 112 | Proprietary crypto → **security testing in SDLC** | Never roll your own crypto | Open design (Kerckhoffs) | Proprietary crypto = wrong |
| 108 | Destroy → **multiple overwrites** *(debatable)* | "Erasure" wording; destruction is strongest for HDDs | Clear/purge/destroy; SSDs can't be overwritten reliably | Erasure = overwrite (HDD) |
