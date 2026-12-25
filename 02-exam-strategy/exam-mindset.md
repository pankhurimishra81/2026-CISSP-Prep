# Exam mindset rules

> Source: CISSP Study Tracker (Claude Sheet), exported 25 Dec 2026. The live tracker stays the master copy.

## Core mindset

1. Answer as a senior security leader / risk advisor to executives – not as a technician fixing a box
2. Ask: 'Which option reduces the MOST risk to the organization?' – balance risk vs cost, practicality, business impact
3. Protect the organization, not a single system – frame every scenario around business risk
4. Security exists to support business goals – the best answer aligns with business objectives, not perfect security
5. You advise; senior management decides and owns risk. Accountability can't be delegated
6. Policy before technology – technology enforces policy, it doesn't replace it
7. People → Process → Technology: address people and process before tools
8. Fix the ROOT CAUSE over the symptom; a compensating control (e.g., WAF) is weaker than fixing the cause
9. Proactive beats reactive: risk management and governance over firefighting
10. Mindset over memorization – technical knowledge is context to judge each option's risk

## Priority rules

11. HUMAN LIFE SAFETY FIRST – always, above data, systems, money
12. Assess / understand before acting – risk assessment or investigation before a fix
13. Follow the process (change management, IR plan, BCP) – never go rogue, even to help
14. Escalate significant risks to senior management / board – that's governance, not passing the buck
15. Start any program (BCP, security program, pen test) with senior management support / written approval — *broken in tests: 🟡 row 178 (classify first)*
16. Identify and classify assets BEFORE protecting them – you can't protect what you don't know
17. When options are equal: Prevent > Detect > Correct
18. Pick the 'prudent person' answer – due care (do it) and due diligence (verify first)
19. Risk acceptance can be correct if low, documented and proportionate; ignoring risk (rejection) never is
20. A control should never cost more than the value it protects (safeguard value = ALE reduction − cost) — *broken in tests: 🔴 ~20 misreads (R) across tests – biggest single cause*

## Reading the question

21. Read the stem slowly – up to 3 times – and work out what is REALLY being asked before the options
22. Focus on the last sentence (the actual question); long scenarios contain distractor detail — *broken in tests: 🔴 rows 54, 96, 119, 145, 178 (PRIMARY / BEST / PURPOSE)*
23. Spot qualifiers: BEST, FIRST, MOST, NEXT, PRIMARY, LEAST – they change what's tested — *broken in tests: 🟠 row 131 (contain before report)*
24. FIRST = earliest step in the process; BEST = most complete/effective given the constraints
25. Identify YOUR role in the scenario; if none stated, assume the senior security leader — *broken in tests: 🟡 row 131 (stage of incident)*
26. Note the stage: before / during / after an incident; design vs operation – the right action differs — *broken in tests: 🔴 rows 19, 32, 84, 117, 162, 168 (NOT questions)*
27. Negatives (NOT, EXCEPT, LEAST) flip your thinking – slow down on them — *broken in tests: 🔴 rows 28, 104, 120, 143 + LZ ransomware*
28. Answer the question as written – don't add facts or 'what ifs' that aren't there

## Elimination & choosing

29. Cover the options, decide what a CISO would do, THEN pick the closest match
30. Eliminate the 2 clearly wrong answers first, then compare the last two carefully
31. Eliminate answers that are technically correct but too narrow or wrong for the context — *broken in tests: 🟠 row 109 (UEM) – but NAMING → most specific: row 151 (SCP)*
32. Two right answers? Choose the broader 'umbrella' one that includes the other — *broken in tests: 🟠 rows 20, 49, 169 ('always', 'requires')*
33. Be wary of absolutes: always, never, all, immediately – usually wrong
34. Be wary of knee-jerk actions: shut down, unplug, fire the employee, call police, wipe the system
35. Torn between technical vs policy/process/training/governance? Lean non-technical (a tendency, not a law) — *broken in tests: 🟠 rows 132 (DLP), 147 (CDN), 149 (IoT), 179 (COPE)*
36. Check your choice solves the problem in the stem – not a side issue
37. Use your methods: 3-step model check (BLP/Biba), SOC tree, 'non-repudiation = digital signature', look-alike pairs
38. Unfamiliar tech? Fall back on principles: least privilege, defense in depth, secure by design, separation of duties
39. Go with your first reasoned answer; change only with a clear reason – avoid second-guessing

## CAT & time

40. 100–150 questions, 3 hours, NO going back – commit and move on
41. Pace about 1 minute per question; glance at the clock every 10–15 questions
42. Questions feel harder = you're likely doing well. Feeling like you're failing is normal
43. Stopping at 100 or going to 150 tells you nothing – don't interpret it
44. 25 questions are unscored trials – a strange question may not even count; don't let it rattle you
45. Need a reset? A short break is allowed, but the clock keeps running

## Final week & exam day

46. Final week: reinforce, don't learn new material; target your 2–3 weakest areas — *broken in tests: 🔴 7 exact repeats after 8 pm on 17 Dec*
47. Review explanations of wrong/guessed answers – spend as long reviewing as testing
48. No late-night cramming in the last 3 days; 7–8 hours' sleep the night before
49. Day before: max 1 hour light review; confirm route, time, ID. Exam day: eat, no notes in the last hour
50. At the start, jot a cue on your note board – 'CEO / risk advisor' – and glance at it when torn

## From my misses

51. NOT question? Mark every option T/F in your head, then pick the single F — *broken in tests: 🔴 rows 117, 162, 168*
52. Select-all: count what the stem promises ('seven principles') and count your picks — *broken in tests: 🟠 rows 174, 185*
53. NAMING a thing → most specific term (SCP over SSH, PHI over PII). CHOOSING the best solution → umbrella (UEM over MDM) — *broken in tests: 🟠 rows 109, 151*
54. Map the scenario in one sentence: [Threat] exploits [Vulnerability] via [Exploit] → [Risk] to [Asset] — *broken in tests: 🟠 rows 138, 146*
55. One word from a different topic (iSCSI, OSPF, ROT13) makes the whole option wrong, however good the rest sounds — *broken in tests: 🟡 rows 113, 149*
56. Incomplete is OK; incorrect is out – don't reject a trimmed-but-true option — *broken in tests: 🟡 row 144*
