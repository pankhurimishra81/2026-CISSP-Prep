# 27 Dec practice test review (final full test)

Score **106/140 = 75.7%**, two days before the real exam. 34 misses, logged in the tracker (rows 339–372) and in [all test misses](test-misses.md).

| Domain | Misses |
| --- | --- |
| D1 Security & Risk Management | 5 |
| D2 Asset Security | 5 |
| D3 Security Architecture & Engineering | 7 |
| D5 Identity & Access Management | 5 |
| D6 Security Assessment & Testing | 1 |
| D7 Security Operations | 8 |
| D8 Software Development Security | 3 |

**Pattern:** only 6 of 34 were knowledge gaps. The rest were reading the stem (R) or picking a "good" answer that wasn't the *best fit* (C). The same five traps as every earlier test, which is why logging misses by theme pays off. Debatable answer keys are marked *(debatable)*.

## 1. Use the stem’s unique detail (8 misses, plus 2 from the same week)

One phrase in the stem decides the answer. Find it before reading the options.

| Q | I chose → correct | The detail I missed | Hook |
| --- | --- | --- | --- |
| 8 | Automatic encryption → **data localisation options** | "Wide range of data protection laws" = where data lives | Many laws → where data lives |
| 20 | BCP training → **temporary relocation site** | "Sudden loss of facility" | Lost building → alternate site |
| 33 | Public key → **digital signature** | Integrity *and* authenticity | Integrity + origin = signature |
| 38 | Encrypt local drives → **centralised secure storage** | Risk is data *loss*, not disclosure | Loss → central/backed up; leak → encrypt |
| 72 | Allow + block lists → **emphasise allowlisting** | "Which to EMPHASISE" for ransomware | Ransomware → only known-good runs |
| 107 | Easy-to-remember PIN → **silently alerts police** | "Effectiveness" of a duress code | Duress = silent |
| 118 | Dry pipe → **high-pressure water mist** | "Limited water" | Save water → mist |
| 130 | Physical security system → **IoT source code** | "Intellectual property and competitive advantage" | IP → source code |
| 139 (24 Dec) | Microwave link → **VPN** | "Public infrastructure" + confidentiality | Public network → VPN |
| D4 drill Q7 | FCoE across WAN → **FCIP** | "IP WAN", 500 km = must be routable | FCoE stays home; FCIP has IP, can travel |

## 2. Acted before knowing (3 misses)

| Q | I chose → correct | Hook |
| --- | --- | --- |
| 29 | Segment network → **check change management logs** | Unknown? Verify before you act |
| 46 | Isolate server → **investigate command context** (UEBA alert) | Alert ≠ incident: investigate first |
| 121 | Misconfiguration → **credential brute force / spraying** (off-hours TGT spike) | Odd auth spike → assume attack |

Rule: **Unconfirmed → investigate. Confirmed and active → contain.**

## 3. Detective when the stem wanted preventive (3 misses)

| Q | I chose → correct | Hook |
| --- | --- | --- |
| 7 | Monthly incident reports → **2FA for contractor staff** *(debatable)* | Prevent first, report second |
| 27 | ML anomaly detection → **automatic patching** | Close the hole before watching it |
| 77 | Sandbox modules → **code signing and verification** | Unverified code → don't run it |

## 4. Privacy and global law (3 misses)

| Q | I chose → correct | Hook |
| --- | --- | --- |
| 4 | Minimise data → **DPIA** | Assess before you minimise |
| 17 | Limit data to non-sensitive → **vendor adheres to home-country standards** | Your data, your standards, by contract |
| 116 | Focus on GDPR → **meet the most stringent standard globally** | Many laws → strictest wins |

## 5. Missed a requirement / generic answer (8 misses)

| Q | I chose → correct | Hook |
| --- | --- | --- |
| 48 | Train users → **adjust roles to cover needed tasks** | Roles follow the job |
| 67 | Tiered staff access → **encrypt at rest and in transit** (hospital IoT) | Real-time IoT data → encrypt everywhere |
| 80 | Anonymise all data → **unified data classification** | Ownership rules → classification |
| 91 | Add HVAC → **hot/cold aisle containment** | Airflow before more air-con |
| 102 | Gentler synthetic traffic → **allowlist test IPs** | Known test traffic → allowlist the source |
| 111 | VPN → **zero trust continuous verification** | All users, all locations → zero trust |
| 122 | Sync cloud with local → **restore critical ops from cloud** *(debatable)* | Restore critical first, from a clean source |
| 128 | Destroy drives → **transfer to encrypted storage, then sanitise** *(debatable)* | Retain data securely, then sanitise |

## 6. Knowledge and look-alikes (9 misses)

| Q | I chose → correct | Hook |
| --- | --- | --- |
| 19 | Shorter TGT lifetime → **rotate KRBTGT (KDC master key)** | Golden ticket = KRBTGT: reset it twice |
| 49 | Replace with TLS → **OAuth for authz + OIDC for authn** | OAuth = access, OIDC = identity |
| 63 | Integral cryptanalysis → **frequency analysis** | Substitution → count the letters |
| 92 | ISO 27001 check → **pen test the software** | Product → test it; organisation → ISO 27001 |
| 93 | CASB per cloud → **container security platform** | CASB = SaaS use, not containers |
| 119 | Central account management → **SSO** *(debatable)* | Federation → SSO across orgs |
| 126 | CIS Controls → **HITRUST CSF** | Healthcare → HITRUST |
| 129 | Daily differential + weekly full → **continuous data protection** | Constant change → continuous backup |
| 137 | API attack → **buffer overflow** | Crash + code execution → overflow |

See [final-week explainers](../04-concepts/final-week-explainers.md) for CDP vs differential, the EOS-server question and the buffer overflow tell-tales.
