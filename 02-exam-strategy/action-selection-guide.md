# CISSP action selection guide

Dec 24, 2026 · @Pankhuri

When a scenario offers training, workshops, interviews, audits, tests or policy changes, the right choice follows from five things in the stem: who is involved, whether the cause is known, what stage you are at, who is accountable, and every requirement listed.

## The 5-question method

Ask these in order before reading the options. Each answer removes one or two options.

1.  **Who is involved?** A few named individuals, one department, the whole organisation, or an outside party (vendor, partner, regulator)?

    - Individuals → individual action (interview, investigation, access change).

    - Whole organisation → organisation-wide action (policy, training, programme, technical control).

    - Outside party → contract, SLA, audit reports, right to audit.

2.  **Is the cause known or unknown?**

    - Unknown (alert, anomaly, *suspected*, *could*, *potential*) → investigate, assess or interview first.

    - Known and confirmed → fix that exact gap.

3.  **What stage are we at?** Planning, before a change, during an incident, after an incident, or ongoing operations. The same action can be right at one stage and wrong at another (see the playbook).

4.  **Who is accountable and who decides?** Senior management owns risk and policy; the CISO advises and runs the programme; owners approve access; HR and legal handle people and law. Never hand accountability to an outsider.

5.  **What are ALL the requirements?** List every one (security + operations, prevent + allow, fast + compliant, protect + respect employee rights). Eliminate any option that misses one.

**Then pick the option that:** acts on the right people, at the right stage, fixes the real cause, keeps accountability inside, and meets every requirement. If two survive, prefer the one that is preventive, lasting and proportionate.

## Toolbox: when each action is right

Each action fits a specific situation. The trap column shows when the exam uses it as a distractor.

| Action                               | What it is                                                                       | Right when                                                                                                             | Trap when                                                                                                                |
|--------------------------------------|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| **Awareness training**               | Teaching staff risks and expected behaviour                                      | The cause is human and widespread (phishing, shadow IT, poor password habits); lack of awareness is the real gap       | The threat is technical (USB malware, unpatched system), or a specific incident with specific people needs investigating |
| **Workshop**                         | Interactive session with a group to explain, gather needs or agree a way forward | You need buy-in and must understand a business need (why departments use shadow IT), or roll out a change across teams | A decision or fix is needed now; nothing is collaborative about the problem                                              |
| **Private interview**                | One-to-one fact-finding with an individual                                       | Specific people, unknown intent, employee rights matter (due process before action)                                    | The problem is organisation-wide, or evidence must be collected forensically first                                       |
| **Formal investigation / forensics** | Evidence-led inquiry with chain of custody                                       | Suspected crime, policy breach or incident; may go to HR, court or regulators                                          | Nothing has happened yet (it is only a vulnerability)                                                                    |
| **Internal audit**                   | Organisation’s own independent function checks controls against policy           | Ongoing assurance; checking whether policies are followed; preparing for an external audit                             | Regulators, shareholders or customers need independent assurance                                                         |
| **External audit**                   | Independent firm attests to compliance (SOX, PCI, ISO certification)             | Regulatory or contractual requirement; stakeholders need an objective opinion                                          | The question is about fixing a known gap now (audits find, they do not fix)                                              |
| **Third-party audit report review**  | Reading a vendor’s SOC 2 Type II, ISO certificate or PCI AoC                     | Validating a provider or vendor against standards                                                                      | Your own internal controls are the issue                                                                                 |
| **Risk assessment**                  | Identify assets, threats, vulnerabilities, impact, likelihood                    | Before a major change (cloud migration, new vendor, new system); deciding where to spend                               | The risk is already confirmed and the stem asks how to fix it                                                            |
| **Gap analysis**                     | Compare current state with a required standard                                   | New regulation or framework to comply with                                                                             | An active incident                                                                                                       |
| **BIA**                              | Find critical functions, MTD, RTO, RPO                                           | Starting BCP/DR planning                                                                                               | Day-to-day security issues                                                                                               |
| **Benchmarking**                     | Compare your process with industry leaders or standards                          | Stem says “aligns with best practices”                                                                                 | Fixing a specific known flaw                                                                                             |
| **Vulnerability assessment**         | Scan and find weaknesses, no exploitation                                        | Routine discovery; inventory of weaknesses                                                                             | The flaws are already confirmed by an audit                                                                              |
| **Penetration test**                 | Authorised exploitation to prove impact                                          | Proving real-world exploitability; needs written approval and rules of engagement                                      | Vulnerabilities already confirmed (just fix them); production financial systems without need                             |
| **Tabletop / walkthrough**           | Talking through a scenario                                                       | Testing a plan cheaply; training the IR or DR team                                                                     | Proving technical recovery works (needs parallel or full test)                                                           |
| **Policy update**                    | Changing the rule set                                                            | Establishing a programme; rules are missing or outdated                                                                | A specific technical threat needs a working control now                                                                  |
| **Technical control**                | Encryption, access control, device control, sandbox, MFA                         | A specific technical threat; the stem says *prevent*, *ensure*, *most effective*                                       | The cause is unknown, or the problem is behavioural and organisation-wide                                                |
| **Access review**                    | Check who has access to what                                                     | Privilege creep, transfers, leavers, orphan accounts                                                                   | Unknown anomaly still being analysed                                                                                     |
| **Monitoring / IDS / SIEM**          | Watch and alert                                                                  | Stem asks for detection or visibility                                                                                  | Stem says prevent, safeguard or protect                                                                                  |
| **Management review / approval**     | Senior decision and risk acceptance                                              | Alignment with policy, regulation or business objectives; accepting residual risk                                      | Technical detail the team can decide                                                                                     |
| **Legal counsel**                    | Advice on law, disclosure, liability                                             | Confirmed breach, notification duties, employment law, contracts                                                       | Only a vulnerability, nothing exploited                                                                                  |
| **Notify regulators / customers**    | External disclosure                                                              | Confirmed breach meeting legal thresholds                                                                              | Unconfirmed alert; unpatched flaw (helps attackers)                                                                      |
| **Consultant / outsource**           | Outside expertise                                                                | Supporting input alongside an internal owner                                                                           | Presented as the main action (accountability cannot be outsourced)                                                       |
| **Disciplinary action**              | HR sanction                                                                      | After facts are established and due process followed                                                                   | Before interviewing or investigating                                                                                     |

## Scenario playbook

The immediate step answers “what FIRST?”. The long-term step answers “what BEST prevents recurrence?”. Read the stem’s verb to know which one it wants.

| Scenario                                                       | Immediate step                                                   | Long-term step                                                                    |
|----------------------------------------------------------------|------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Alert or anomaly, cause unknown (UEBA, SIEM, odd file changes) | Analyse and confirm (triage)                                     | Tune detection; fix root cause once known                                         |
| Confirmed active incident (ransomware spreading)               | Contain (isolate), preserve evidence                             | Eradicate, recover, lessons learned                                               |
| Confirmed breach of personal data                              | Contain, assess scope, involve legal                             | Notify per law (e.g. GDPR 72 hrs), remediate, lessons learned                     |
| Vulnerability found in own product                             | Fix or mitigate (patch, workaround)                              | Secure SDLC so it doesn’t recur; coordinated disclosure with the fix              |
| Audit finds several coding flaws                               | Comprehensive review + planned remediation via change management | Secure SDLC, developer training, SAST/SCA in pipeline                             |
| Specific employees accessed data outside their role            | Private interviews, review logs (due process)                    | Access review, least privilege, targeted training if a gap is found               |
| Widespread shadow IT                                           | Workshops to understand needs + educate                          | Approved list of secure alternatives, CASB, procurement process                   |
| Phishing compromise                                            | Contain account (reset credentials, revoke sessions)             | Phishing awareness training + MFA + email filtering                               |
| Transfer or leaver kept old access                             | Access review across all accounts                                | Automated joiner-mover-leaver process, periodic recertification                   |
| Missing control found before an audit (e.g. no change control) | Implement the missing control                                    | Internal audit to monitor it                                                      |
| New regulation or framework applies                            | Gap analysis                                                     | Update policies, implement controls, internal then external audit                 |
| Major change planned (cloud migration, new vendor)             | Risk assessment                                                  | Management approval of the plan; contract with security terms; ongoing monitoring |
| Vendor must prove compliance                                   | Review third-party audit reports (SOC 2 Type II, ISO)            | Right-to-audit clause, periodic re-review                                         |
| Vendor misses SLA                                              | Performance review meeting with data                             | Remedies, credits, renegotiate; exit only as a last resort                        |
| Process must align with best practice                          | Benchmark against industry/standards                             | Continuous improvement, maturity model                                            |
| EOL or unsupported system                                      | Isolate + compensating controls (bridge)                         | Migrate to supported system                                                       |
| Change could break compliance                                  | Pause and review (change management, CAB)                        | Build compliance checks into change process                                       |
| Testing a security process (alert routing, DR)                 | Use safe, approved test data or a tabletop                       | Regular scheduled tests, document coverage                                        |
| Starting a security programme                                  | Senior management support + policy                               | Standards, procedures, training, metrics                                          |

## What to consider

When two options both seem reasonable, these factors break the tie.

| Factor                              | Question to ask                                                | Favours                                                                        |
|-------------------------------------|----------------------------------------------------------------|--------------------------------------------------------------------------------|
| **Safety**                          | Could anyone be hurt?                                          | Life safety always first                                                       |
| **Scope**                           | Few people or everyone? One system or all?                     | Matching the action’s reach to the problem’s reach                             |
| **Certainty**                       | Do we know the cause?                                          | Unknown → investigate; known → fix                                             |
| **Accountability**                  | Who owns the decision?                                         | Owner or management acts; outsiders only advise                                |
| **Due process and employee rights** | Are individuals’ rights or employment law mentioned?           | Private interviews, facts before action, no blanket surveillance               |
| **Legal and regulatory**            | Is there a confirmed breach or a legal duty?                   | Legal counsel and notification only when triggered                             |
| **Evidence**                        | Could this end up in court or HR?                              | Preserve evidence, chain of custody, before changes                            |
| **Proportionality**                 | Is the response sized to the risk?                             | Not reckless (ignore) and not drastic (shut everything down)                   |
| **Business operations**             | Does the stem mention agility, user experience or uptime?      | Options that secure AND keep the business running (approved alternatives, SSO) |
| **Root cause vs symptom**           | Will this stop it happening again?                             | Process and design fixes for systemic issues                                   |
| **Prevent vs detect**               | Does the stem say prevent, ensure or protect?                  | Preventive controls over monitoring                                            |
| **Cost and practicality**           | Is this realistic for this organisation (size, budget, staff)? | Proportionate, feasible controls (e.g. CIS for a small firm)                   |
| **Change management**               | Is this a production or regulated system?                      | Tested, approved changes over “immediate” fixes                                |

## Signal words and common traps

| Stem says                                             | Points to                                                                   |
|-------------------------------------------------------|-----------------------------------------------------------------------------|
| suspected, potential, could, anomaly, alert, unusual  | Investigate / analyse / interview first                                     |
| identified, confirmed, discovered that X was not done | Fix that exact gap                                                          |
| FIRST                                                 | The earliest correct lifecycle step                                         |
| BEST, MOST effective, long-term                       | The lasting, root-cause fix                                                 |
| prevent, ensure, safeguard, protect                   | Preventive (often technical) control                                        |
| detect, visibility, identify when                     | Monitoring, logging, detection                                              |
| verify, validate, falls within, covered by            | Independent evidence (audit report, certification list, attestation)        |
| aligns with best practices                            | Benchmarking                                                                |
| aligns with policy, regulation or business objectives | Management review and approval                                              |
| employee rights, employment law, morale               | Due process: private interviews, facts first                                |
| widespread, many departments, across the organisation | Organisation-wide fix (training, programme, policy + approved alternatives) |
| agility, user experience, without impeding            | The option that secures AND enables                                         |
| small organisation, no security team                  | Simple, prioritised (CIS Controls, managed services as support)             |

**Traps to reject on sight:**

- **Outsource / hire a consultant** as the main action (accountability stays inside).

- **Notify regulators or users** before a breach is confirmed or a fix exists.

- **Immediate** changes to production or regulated systems without testing.

- **Blanket monitoring or training** of everyone in response to a few individuals.

- **Generic good practice** (MFA, more audits) that doesn’t address the stem’s specific problem.

- **Detective tools** when the stem asks to prevent.

- **Absolute words**: only, solely, all, unrestricted, exempt senior management.

- **Pen testing** flaws an audit has already confirmed.
