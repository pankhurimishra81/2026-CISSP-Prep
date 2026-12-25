# Concept explainers (22–24 Dec)

Short versions of the concepts explained during practice-question reviews.

## Identity: SSO, federation and protocols

| Term | What it is | Hook |
| --- | --- | --- |
| SSO | One login, many apps (the experience) | One key, many doors |
| Federation | Trust across organisations: home IdP authenticates, SP/relying party authorises | Passport across borders |
| SAML 2.0 | XML assertions; enterprise web SSO (principal, IdP, SP) | XML, enterprise |
| OAuth 2.0 | Delegated **authorisation** via scoped access tokens (RFC 6749); PKCE for apps; client credentials for machines | Valet key |
| OpenID 2.0 | Old URL-based login; deprecated | Retired |
| OIDC | Identity layer on OAuth; JSON/JWT **ID token**; "Sign in with Google" | OAuth + ID card |
| Kerberos | AS → TGT → TGS → service ticket + authenticator; port 88; 5-min clock skew; KDC single point of failure | Wristband + ride ticket |
| SCIM | REST/JSON automated provisioning and deprovisioning | HR's robot for accounts |

JIT provisioning creates accounts at first login but can't deprovision; SCIM can.

**Kerberos attacks**: Kerberoasting = many TGS requests for one SPN, crack the service account offline (fix: gMSA, long passwords, AES). Golden ticket = forged TGT (KRBTGT hash). Silver ticket = forged service ticket (no TGS request at the KDC). Pass-the-ticket = reused ticket from another host.

## PKI

- CA signs certificates (X.509) with its private key; **RA verifies identity** but never signs.
- Issue: key pair → CSR → RA checks → CA signs. Use: browser verifies the chain (root → intermediate → server), validity, name, revocation (CRL periodic, **OCSP real-time**, OCSP stapling).
- **CPS** = Certification Practice Statement, the CA's procedure manual (how it issues, revokes, protects keys). CP = policy (what), CPS = practice (how); RFC 3647.
- Pinning stops MITM via rogue CAs. Wildcard covers one subdomain level; SAN covers named domains.

## Cryptography

- **Hybrid**: asymmetric authenticates and exchanges the key; symmetric (AES/SRTP) encrypts the bulk data. PKI carries the key, AES carries the voice.
- **PFS**: ephemeral DHE/ECDHE key per session; stealing the long-term key later can't decrypt recorded sessions. Mandatory in TLS 1.3.
- **AES-GCM**: never reuse a nonce under one key (keystream reuse exposes plaintext; GHASH key recoverable → forgeries). Fix: per-worker keys, prefix + persisted counter, random nonces with rotation, or GCM-SIV.
- **Implementation vs cryptanalytic attacks**: broke the maths = cryptanalysis; stole the key from storage (hard-coded in firmware) = key extraction, an implementation attack. Fix: TPM/HSM, unique per-device keys.
- **Frequency analysis** needs volume: short text defeats it; Caesar/substitution are its victims; defeated by polyalphabetic, OTP, modern ciphers.
- **Traffic (metadata) analysis**: who, when, how much — insight without decrypting. Steganography = hidden; cryptography = scrambled.
- **Digital signature vs watermark vs DRM**: proof (authenticity, integrity, non-repudiation) vs label vs lock.
- **Quantum**: Shor breaks RSA/ECC/DH; Grover halves symmetric strength (use AES-256); PQC = ML-KEM, ML-DSA; QKD sends keys as photons, eavesdropping is detected.

## Platform security

- **Measured boot + remote attestation**: boot components hashed into TPM PCRs; TPM signs a quote (with nonce); an independent service compares with golden values. Secure boot blocks; measured boot records; attestation proves it to someone else.
- **Extensions**: a signature proves who wrote the code, not what it does. "Even if defective" → sandbox / least-privilege file access.
- **Prepared statements**: bind the values; map structure (sort columns, ASC/DESC) through a server-side allow-list.
- **Third-party code flaw** (buffer overflow in vendor app): vendor fixes it via contract; preventive compensating controls until then.

## Data and privacy

| Role | Does | Hook |
| --- | --- | --- |
| Controller (GDPR) | Decides why/how; reports breaches to the regulator within 72 hrs | Decides |
| Processor (GDPR) | Acts on documented instructions; tells the controller of breaches; Art. 28 DPA contract | Obeys |
| Sub-processor | Processor's subcontractor; needs controller authorisation | Helper |
| Data subject | Holds the rights (access, erasure, portability) | The person |
| DPO | Independent adviser and monitor; makes no decisions | Watchdog |
| Owner | Classifies, accountable inside the company | Classifies |
| Custodian | Implements (backups, encryption) | Implements |
| Steward | Data quality and definitions | Cleans |

A processor that starts deciding purposes becomes a controller.

- **EU-US Data Privacy Framework**: a list, not a country. Verify the exact entity is **active** on the DPF List with the right coverage (HR vs non-HR). Parent listed or application pending = not covered. Fallback: SCCs + TIA.
- **Synthetic data**: realistic fake records with no real people (test/dev). Masking = blur, tokenisation = swap (vault), pseudonymisation = reversible, anonymisation = irreversible. Synthetic *transactions* (D6) = a robot user testing a system.
- **CASB vs DLP vs DRM**: cloud / shadow IT = CASB; content leaving by any channel = DLP; control after distribution = DRM.

## Governance and frameworks

| Framework | Use | Hook |
| --- | --- | --- |
| CIS Controls (IG1) | Small org, no team, essential controls | To-do list |
| ISO 27001 | Certifiable ISMS | Certificate |
| NIST CSF 2.0 | Outcomes: Govern, Identify, Protect, Detect, Respond, Recover | Compass |
| COBIT | IT governance, board level | Boardroom |
| NIST 800-53 | Federal control catalogue | Encyclopaedia |
| SAMM | Software security maturity (5 functions, levels 0–3) | Security + software |
| CMMI | Generic process maturity (levels 1–5) | Process ladder |
| BSIMM | Descriptive benchmark vs peers | Mirror |

**NIST RMF (800-37 r2)**: Prepare → Categorize (FIPS 199) → Select (800-53) → Implement → Assess (800-53A) → Authorize (ATO, management accepts risk) → Monitor. *People Can See I Am Always Monitoring.*

**Security by design (Saltzer & Schroeder)**: economy of mechanism, fail-safe defaults, complete mediation, open design, separation of privilege, least privilege, least common mechanism, psychological acceptability. Secure by default = ships locked down.

## Risk maths

- SLE = AV × EF; ALE = SLE × ARO; 100-year flood = ARO 0.01.
- Chance of at least one event in n years = 1 − (1 − p)ⁿ (10-year lease, 1% → ~9.6%). Not in the Sybex OSG; n × p is a quick upper estimate.
