# CISSP memory sheet 1: Cryptography

Dec 18, 2026 · @Pankhuri

## How to use this sheet

Everything about crypto that the exam expects you to recall from memory, on one page. Use it for the 15-minute morning brain dump.

1.  Close this sheet. On a blank page, write the **brain-dump checklist** (last section) from memory.

2.  Open the sheet and check each item. Circle what you missed.

3.  Read only the circled items again at night (10 minutes).

Repeat on Sat 19 and Wed 23 Dec.

## Symmetric algorithms (one shared key)

Symmetric = fast, good for bulk data, but key distribution is hard and there is no non-repudiation. Old algorithms use 64-bit blocks; the AES generation uses 128-bit blocks.

| Algorithm          | Block size (bits) | Key size (bits) | Remember it by                                                            |
|--------------------|-------------------|-----------------|---------------------------------------------------------------------------|
| **DES**            | 64                | 56              | 16 rounds; broken. Effective key 56 (64 with parity);;;;;;;;;;;;;;;;;;;5r |
| **3DES**           | 64                | 112 or 168      | 48 rounds; deprecated. 2DES fails to meet-in-the-middle                   |
| **AES** (Rijndael) | 128               | 128 / 192 / 256 | Rounds 10 / 12 / 14. Current US standard                                  |
| **Blowfish**       | 64                | 32–448          | Fast, free; used in bcrypt                                                |
| **Twofish**        | 128               | up to 256       | AES finalist, Blowfish’s successor                                        |
| **IDEA**           | 64                | 128             | Used in PGP                                                               |
| **RC4**            | Stream            | 40–2048         | Stream cipher in WEP; broken                                              |
| **RC5**            | 32 / 64 / 128     | 0–2040          | Variable everything                                                       |
| **RC6**            | 128               | 128 / 192 / 256 | AES finalist                                                              |
| **Skipjack**       | 64                | 80              | Clipper chip; supports key escrow                                         |
| **CAST-128**       | 64                | 40–128          | CAST-256 was an AES finalist                                              |

**Hook:** *64-bit block = the old club (DES, 3DES, IDEA, Blowfish, Skipjack). 128-bit block = the AES club (AES, Twofish, RC6).*

**Key count:** n(n−1)/2. 10 people = 45 keys.

## Asymmetric algorithms (public + private key pair)

Asymmetric = slow, but solves key distribution and gives non-repudiation. In practice it exchanges a symmetric session key (hybrid crypto, as in TLS).

| Algorithm          | Hard maths problem          | Used for                | Remember it by                                                                                        |
|--------------------|-----------------------------|-------------------------|-------------------------------------------------------------------------------------------------------|
| **RSA**            | Factoring large primes      | Encryption + signatures | 2048+ bit keys today                                                                                  |
| **Diffie-Hellman** | Discrete logarithm          | **Key exchange only**   | No authentication → open to man-in-the-middle                                                         |
| **ElGamal**        | Discrete logarithm          | Encryption + signatures | Extends Diffie-Hellman; **doubles** message length                                                    |
| **ECC**            | Elliptic curve discrete log | Encryption + signatures | Same strength with **much shorter keys**: Sybex says 160-bit ECC ≈ 1,024-bit RSA. Good for mobile/IoT |
| **DSA**            | Discrete logarithm          | **Signatures only**     | Part of the DSS                                                                                       |

**Key count:** 2n. 10 people = 20 keys.

**Digital Signature Standard (FIPS 186-4)** approves only **DSA, RSA, ECDSA**. Hook: *DRE*. ElGamal is not in it.

## Hashes, HMAC and digital signatures

A hash output is **always a fixed length**, whatever the size of the input. A 2,048-byte message still gives a 256- or 512-bit SHA-2 digest.

| Hash       | Digest size (bits)    | Status                              |
|------------|-----------------------|-------------------------------------|
| MD5        | 128                   | Broken (collisions)                 |
| SHA-1      | 160                   | Deprecated                          |
| **SHA-2**  | 224 / 256 / 384 / 512 | Current                             |
| **SHA-3**  | 224 / 256 / 384 / 512 | Current (different internal design) |
| RIPEMD-160 | 160                   | Rarely tested                       |

**What each tool gives you:**

| Tool                                                          | Integrity | Authenticity | Non-repudiation                   | Confidentiality |
|---------------------------------------------------------------|-----------|--------------|-----------------------------------|-----------------|
| Hash                                                          | Yes       | No           | No                                | No              |
| **HMAC** (hash + shared secret key)                           | Yes       | Yes          | **No** (both sides share the key) | No              |
| **Digital signature** (hash signed with sender’s private key) | Yes       | Yes          | **Yes**                           | **No**          |
| Encryption                                                    | No        | No           | No                                | Yes             |

**Hook:** *Signature = integrity + who sent it + can’t deny it. Never secrecy.*

**2,048 bits** is a typical RSA **key** size, never a hash size.

## Which key? (your most repeated crypto miss)

First ask what the goal is. Secrecy uses the **recipient’s** keys; signatures use the **sender’s** keys.

| Goal                                        | Whose key pair  | Lock / sign with                                          | Unlock / verify with                                        |
|---------------------------------------------|-----------------|-----------------------------------------------------------|-------------------------------------------------------------|
| **Secret message** (confidentiality)        | Recipient (Bob) | Bob’s **public** key                                      | Bob’s **private** key                                       |
| **Signature** (integrity + non-repudiation) | Sender (Alice)  | Alice’s **private** key                                   | Alice’s **public** key                                      |
| **Both**                                    | Both pairs      | Sign with Alice’s private, then encrypt with Bob’s public | Bob decrypts with his private, verifies with Alice’s public |

**Hook:** *Secret → the recipient’s padlock (anyone can snap it shut, only they can open it). Signed → the sender’s seal (only they can stamp it, anyone can check it).*

**Key counts**

| People | Symmetric: n(n−1)/2 | Asymmetric: 2n |
|--------|---------------------|----------------|
| 2      | 1                   | 4              |
| 10     | 45                  | 20             |
| 100    | 4,950               | 200            |

## Block cipher modes

ECB is the weakest mode; GCM is the modern choice because it adds authentication.

| Mode                            | How it works                                               | Key exam fact                                               |
|---------------------------------|------------------------------------------------------------|-------------------------------------------------------------|
| **ECB** (Electronic Codebook)   | Each block encrypted alone                                 | Same plaintext → same ciphertext, so patterns show. Weakest |
| **CBC** (Cipher Block Chaining) | Each block XORed with the previous ciphertext; needs an IV | Errors propagate to the next block                          |
| **CFB** (Cipher Feedback)       | CBC turned into a stream cipher                            | Streaming version of CBC                                    |
| **OFB** (Output Feedback)       | XOR with a keystream made from the IV                      | **No** error propagation                                    |
| **CTR** (Counter)               | Encrypts a counter, XORs the result                        | Blocks can be processed **in parallel**                     |
| **GCM** (Galois/Counter)        | CTR + authentication tag                                   | Confidentiality **and** integrity                           |
| **CCM**                         | CTR + CBC-MAC                                              | Confidentiality and integrity (used in WPA2)                |

**Hook:** *ECB = Every Copy Betrays (identical blocks look identical). GCM = Gives Confidentiality + MAC.*

## PKI and certificates

A certificate (X.509) binds a public key to an identity, and a trusted CA signs it.

| Term                            | What it means                                                              |
|---------------------------------|----------------------------------------------------------------------------|
| **CA** (Certificate Authority)  | Issues and signs certificates                                              |
| **RA** (Registration Authority) | Verifies the requester’s identity for the CA; can’t issue                  |
| **CSR**                         | Certificate Signing Request: you send your public key to the CA            |
| **CRL**                         | List of revoked certificates’ **serial numbers**, signed by the CA         |
| **OCSP**                        | Live check on **one** certificate: good / revoked / unknown                |
| **OCSP stapling**               | The web server attaches a recent OCSP answer itself (faster, more private) |
| **Certificate pinning**         | App accepts only a specific certificate or key for a site                  |
| **Key escrow**                  | A third party holds a copy of the key (Skipjack/Clipper)                   |
| **Key recovery**                | Authorised retrieval of a lost key                                         |

**Outdated protocols:** SSL 2.0 and 3.0 are broken (POODLE). TLS 1.0 and 1.1 are retired. **TLS 1.2 is acceptable; TLS 1.3 is best.**

**Hook:** *CRL = a blacklist of serial numbers. OCSP = phone the CA about one certificate.*

## Crypto attacks and countermeasures

Name the attack by **what the attacker has or watches**.

| Attack                     | What the attacker has or does                              | Countermeasure                                                             |
|----------------------------|------------------------------------------------------------|----------------------------------------------------------------------------|
| **Brute force**            | Tries every possible key                                   | Longer keys, account lockout                                               |
| **Ciphertext only**        | Has only encrypted text                                    | Strong algorithm                                                           |
| **Known plaintext**        | Has some plaintext **and** its matching ciphertext         | Strong algorithm, unique keys                                              |
| **Chosen plaintext**       | Can encrypt text of their choice                           | Strong algorithm                                                           |
| **Chosen ciphertext**      | Can get chosen ciphertext decrypted                        | Padding checks, authenticated encryption                                   |
| **Frequency analysis**     | Counts letter patterns in ciphertext                       | Beats substitution ciphers; **not** transposition (same letters, shuffled) |
| **Meet-in-the-middle**     | Attacks double encryption from both ends                   | Why 2DES is useless; use 3DES/AES                                          |
| **Birthday**               | Finds two inputs with the same hash (collision)            | Longer hash (SHA-256+)                                                     |
| **Rainbow table**          | Precomputed hash → password lookups                        | **Salt** each password                                                     |
| **Replay**                 | Captures and resends valid traffic                         | Timestamps, nonces, session tokens                                         |
| **Side channel**           | Watches the **device**: power, timing, EM (TEMPEST), sound | Shielding, constant-time code                                              |
| **Man-in-the-middle**      | Sits between two parties, reads/changes traffic            | Mutual authentication, certificates                                        |
| **Downgrade**              | Forces a weaker protocol version                           | Disable old versions (SSL, TLS 1.0/1.1)                                    |
| **Pass the hash**          | Reuses a stolen NTLM hash                                  | Kerberos, credential guard                                                 |
| **Fault / implementation** | Exploits how it was coded or built                         | Tested libraries, secure coding                                            |

**Hook:** *Watching the device = side channel. Counting letters = frequency analysis. Someone in the middle = MITM (ARP/DNS spoofing are just ways to get there).*

## Brain-dump checklist

Write these from memory before opening the sheet. Tick each one you got fully right.

- [ ] AES block size and its three key sizes

- [ ] DES key size and 3DES key sizes

- [ ] Which symmetric algorithms use 64-bit blocks vs 128-bit blocks

- [ ] Symmetric and asymmetric key-count formulas, and the answer for 10 people

- [ ] The five asymmetric algorithms and the hard maths problem behind each

- [ ] Which asymmetric algorithm does key exchange only

- [ ] The three algorithms in the Digital Signature Standard

- [ ] Digest sizes for MD5, SHA-1 and SHA-2

- [ ] What HMAC gives you vs what a digital signature gives you

- [ ] Which key encrypts and decrypts a secret message; which signs and verifies

- [ ] The weakest block mode and why; which mode adds authentication

- [ ] What a CRL contains; how OCSP differs

- [ ] Which SSL/TLS versions are broken, retired, OK, best

- [ ] Five crypto attacks and the countermeasure for each

- [ ] What a side-channel attack watches
