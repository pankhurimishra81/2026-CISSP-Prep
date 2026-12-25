# Traps and question decoding

What to do with long scenario questions, built from the patterns behind my misses (21–24 Dec).

## Before locking in any answer

1. What is the stem's **goal**, and what are **all** its requirements?
2. Is the cause **known or unknown**?
3. Does my answer **fix it directly**, or does it just monitor, hand off or generalise?

Reading routine for long stems: read the **last line first** → skim the options → find role, stage and constraint → one-line summary → eliminate.

## The six judgment traps

| # | Trap | Rule |
| --- | --- | --- |
| 1 | Missed one of the stem's requirements | List every requirement (*prevent + allow*, *robust + don't block*, *secure + deadline*). The answer must meet all of them. |
| 2 | Ignored the stem's unique detail | Details like *global, hostile, communication, distributed* are there on purpose. Pick the option that uses them. |
| 3 | Acted before knowing | *Alert, potential, could, may, suspected* → investigate first. A confirmed gap → fix it. |
| 4 | Detective tool when the stem wants prevention | Circle the verb. *Prevent, safeguard, ensure* → preventive control. Monitoring is right only when the stated gap **is** lack of monitoring. |
| 5 | Handing it to someone else | Outsource / consultant / third party is almost never right. The accountable party acts; outsiders advise. |
| 6 | Generic "always good" answer | MFA, legal, audits, training: right only when the stem's problem is about them. |

## Known vs unknown

| Stem says | It's a… | First move |
| --- | --- | --- |
| "identified that X was not done", "confirmed", "found" | Known gap | Fix that gap |
| "could", "potential", "may", "anomaly", "alert" | Unknown | Investigate / assess / analyse |
| "vulnerability discovered", "could allow" | Vulnerability | Fix or mitigate (patch); no legal or disclosure yet |
| "data accessed", "exfiltrated", "breach confirmed" | Breach | Contain → assess → legal / notification |

## Compensating controls

A temporary control is right **only when the gap is known AND the control fully closes it AND it fits the stated constraints**.

- ✅ PCI POS with no in-transit encryption + holiday deadline → temporary VPN (closes the gap, keeps PCI).
- ✅ Legacy system can't meet a control + audit coming → assess, compensate, document, remediation plan.
- ❌ AML monitoring at a large bank with no spare staff → manual review (doesn't scale, breaks the resource constraint).
- ❌ ML data sources *may* be insecure → temporary access controls (gap unknown; integrity not fixed). Assess first.
- Reject absolute wording: *regardless of*, *at all costs*, *never*, *unrestricted*.

## Technical vs administrative

| Root cause | Answer type |
| --- | --- |
| Human (phishing, social engineering, shadow IT) | Training / awareness (+ approved alternatives) |
| Technical (USB malware, unencrypted data, open endpoints) | Technical control (device control, encryption, authentication) |
| Specific people, unknown intent, employee rights | Private interviews, due process, facts before action |
| Organisation-wide behaviour with a business cause | Educate + give a safe option |

Quick test: *"If a user ignores this control, does it still work?"* Training and forms fail it; encryption and device control pass.

## Encryption vs authentication

| Stem's problem | Prioritise |
| --- | --- |
| Who can access (no auth, open endpoints, excess access) | Authentication / access control |
| Data exposed if storage or a device is lost, or intercepted in transit | Encryption |
| Sensitive data on exposed assets (edge devices, containers) | Encryption |

Open door? Lock the door. Encryption only helps when someone gets past the door.

## Real world vs exam

When real-world habit conflicts with an option, ask what a careful security manager does **first**: usually verify before trusting.

- Third-party libraries: exam = verify before integration (SCA/SAST); "always update to latest" isn't vetting.
- Vendor in a SLA breach: use the SLA (review meeting → remedies → escalate → exit last). Don't fix their problem with your money.
- Vendor compliance: read their independent audit report (SOC 2 Type II / ISO). You can't monitor inside their house.

## Signal words

| Stem says | Points to |
| --- | --- |
| verify, validate, falls within, covered by | Eligibility evidence: right entity + active + right scope (certification list, AoC, certificate scope) |
| aligns with best practices | Benchmarking |
| aligns with policy / regulation / business objectives | Management review and approval |
| MOST crucial / essential / foundational | The prerequisite: which one makes the others pointless if missing? |
| hinder, NOT, EXCEPT, LEAST | Mark each option T/F first |

## Synonyms the exam uses

| Exam may say | Means |
| --- | --- |
| Bind parameters / bound variables / placeholders | Prepared statements / parameterised queries |
| Traffic-copy path / mirror port | SPAN (or a TAP) |
| Hardware address / physical address | MAC address |
| Allow list / permit list | Whitelist |
| Deny list / block list | Blacklist |
| Access control vestibule | Mantrap |
| Inert / benign / synthetic records | Test data, not live malware |
| Self-propagating sample | Worm |
| Evidence of boot state | TPM remote attestation |
| Result headers / authentication results | SPF / DKIM / DMARC verdicts |
| Relying party | Service provider (federation) |
| Map to predefined templates | Allow-list |
| Append / keep current query assembly | Concatenation → injection risk |

Unfamiliar term? Translate it into what it **does**, then answer the concept you know.
