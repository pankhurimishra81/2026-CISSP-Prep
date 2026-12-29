# 30 Days, 3,000 Questions, 1 Cold Coffee: How I Passed the CISSP

> **In short:** you are here to win it, and you will win it. (I stole that line from someone.)

I passed the CISSP on 29 December 2026, about a month after deciding to take it. I picked an exam date first and planned backward from it, so every day had a clear job.

This repo is my way of giving back to the community that helped me so much. It isn't a diary: it's the resources, methods and tips I'd want if I were starting today.

My background is 20 years in technology and product, but only 2 of them dedicated to cybersecurity. That gap made me doubt my candidature and my skill set. If you feel the same, the doubt is common and you can work through it.

## The plan: working backward from the exam date

I booked the exam one month ahead, and booking it made the goal real. From that date I worked back in three 10-day blocks:

1. **Days 1–10: cover the content.** One round of the Sybex Official Study Guide, with Pete Zerger's videos alongside. Skim the domains you've worked in and read the rest for the concepts. I had the time, so I read the remaining chapters in full.
2. **Days 11–20: practise at volume.** Focus on the test bank, with a full practice test every 2 days.
3. **Days 21–30: find and fix weak spots.** Keep identifying weak areas and fixing the underlying concept behind each miss, and continue a full practice test every 2 days.
4. **Final days: rehearse and taper.** Take full practice tests in exactly the same time slot as your real exam, then keep the last day light: notes, mind maps, no full practice test, and an early night.

I used the official ISC2 exam outline (effective April 2024) as the checklist, so nothing on it was left untouched. My actual day-by-day plan is in [study-plan.md](../06-plan-and-progress/study-plan.md).

**Time commitment:** I was between jobs, so I could study about 5–6 hours a day for roughly a month, around 150–180 hours in total. If you're working full time, plan a longer runway with the same structure.

## Resources I used

In total I worked through about 3,000 practice questions.

**If you pick only three:**

1. [Sybex Official Study Guide](https://amzn.in/d/0d4gwwfO): where I started, and my base for every domain.
2. LearnZapp: my main test bank and practice tests.
3. [Pete Zerger's videos](https://www.youtube.com/@InsideCloudAndSecurity): complete domain reviews.

**Everything I used:**

| Resource | What I used it for |
| --- | --- |
| [Sybex CISSP Official Study Guide](https://amzn.in/d/0d4gwwfO) | Main reading, domain by domain |
| [ISC2 CISSP exam outline](https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline) | Checklist of every topic; final-week coverage check |
| Wiley test bank (with the Sybex guide) | Chapter checks while reading |
| LearnZapp | Practice on the go; style similar to Wiley |
| [Pete Zerger (Inside Cloud and Security)](https://www.youtube.com/@InsideCloudAndSecurity) | Domain reviews, 2024 outline changes, exam mindset |
| Pete Zerger's full-domain videos: [one](https://youtu.be/D89-7rTFgw4), [two](https://youtu.be/XZr2wLKdoVc), [three](https://youtu.be/_nyZhYnCNLA) | Complete domain reviews |
| [Destination Certification](https://www.youtube.com/@destcert) mind maps | Fast revision of how topics connect |
| [RooCloud](https://www.youtube.com/@roocloud) | Short, focused videos for Domain 4, my weakest domain |
| Udemy (1,200 CISSP questions, 6 exams) | Harder, wordier questions; good for stamina |
| CertPreps | Full timed practice tests |
| Claude (AI study partner) | Explaining misses, targeted quizzes, mind maps, my study tracker |

Mixing banks mattered. Each one has its own style, and the real exam feels different again, so variety kept me from memorising answers.

**What it cost:** roughly USD 1,200 in total. About USD 1,000 went on the exam with the peace-of-mind (retake) option, and the rest on the book, apps and practice tests. Prices vary by region and change over time, so check ISC2's site for current fees. The retake add-on isn't required; I passed on the first attempt, so I can't say whether it's worth it.

## How I reviewed: every miss logged

The review taught me more than the tests. For every wrong answer I logged the same five things:

- **What I chose vs the correct answer**, e.g. isolate the server → investigate first
- **Gap type**: knowledge, concept, reading or memory slip
- **Domain and theme**, e.g. D7, "acted before knowing"
- **Lesson**, e.g. an alert is not a confirmed incident
- **Hook**, e.g. "Unconfirmed → investigate; confirmed → contain"

All 371 of mine are in [test-misses.md](../05-misses/test-misses.md), grouped by theme in [hooks-by-theme.md](../05-misses/hooks-by-theme.md). The tracker itself is in [tracker/](../tracker/) as an .xlsx with one CSV per tab, so you can copy the columns for your own.

After a few hundred entries, patterns showed. Most of my misses were not knowledge gaps but reading and judgment. My recurring traps:

- **Missing the stem's unique detail**: one phrase ("IP WAN", "intellectual property", "limited water") decides the answer.
- **Acting before knowing**: choosing a drastic fix when the situation still needed verifying.
- **Detective when the stem asked to prevent**, or the reverse.
- **Generic answers** ("add MFA", "train users") that don't fix the specific problem.
- **Look-alike terms**: due care vs due diligence, OAuth vs OIDC, RADIUS vs TACACS+, SLR vs SLA.

## Exam mindset and techniques

The CISSP rewards a risk advisor's judgment, not a technician's reflex. These rules carried me:

- **Read the last line first.** Look for FIRST, BEST, MOST or LEAST, then read the scenario with that in mind.
- **Find the one detail that rules the others out.** Four options are often all reasonable; the stem names the one that fits.
- **Unconfirmed → investigate. Confirmed and active → contain.** People's safety always comes first.
- **Think like management.** Who owns the risk, who decides, and what fixes the root cause.
- **Answer the question as framed.** "In the context of intellectual property" means rank by IP value, not by what matters most in real life.
- **Don't worry if you're fast.** I finished all 150 questions in about 1 hour 45 minutes, well inside the 3 hours. Practising pace on full tests probably helped. Finishing early isn't a bad sign.
- **Don't read too much into the signs.** The exam has 100 to 150 questions; don't interpret anything from getting fewer or more. Whether a question takes you too long or too little time, just keep going.
- **Expect to feel unsure.** The adaptive exam gives harder questions when you're doing well. I walked out 90% sure I had failed, and I had passed. Rely on your effort and the knowledge you have built.
- **Plan something for after, whatever the result.** I planned a cold coffee at the Starbucks nearby, either to celebrate or to sulk. 😉

More in [02-exam-strategy/](../02-exam-strategy/).

## Tips for anyone starting now

### People and mindset

- **Don't hesitate to reach out.** The CISSP community is strong and eager to help. You might make friends along the way.
- **Identify your anchors and lean on them.** You will need them more than you realise.
- **Celebrate small wins.** A better domain score or a finished chapter counts.
- **Keep your cool.** It matters most, on study days and on exam day.

### Planning

- **Book the date first, then plan backward.** A fixed date turns intention into a schedule.
- **Keep tailoring your plan.** You get new evidence every day from your scores and misses; let it change what you study next.
- **Use the official outline as your checklist**, and make sure its version matches your exam date. A new outline takes effect on 15 April 2027, and Pete Zerger has already published a video on the changes. *Everything in this repo follows the 2024 outline.*
- **Check the experience requirement.** To be certified, you need five years of paid experience in two or more of the eight domains. You can sit the exam before that: if you pass without the full experience, you become an Associate of ISC2 while you build it.

### Resources

- **Don't stick to one resource, but you don't need too many.** A good mix: one source that covers the full syllabus, videos for complete domains, and short videos for the topics where you are weak.
- **Use AI as a study companion** to explain misses, quiz you on weak spots and organise your notes.

### Practice

- **Do both full tests and domain-wise tests.** Full tests build stamina; domain tests find gaps.
- **Expect different sources to give different results.** My full practice tests ranged from 65% to 75% across sources, and I passed. Look at the trend, not one score. Mine are in [scores.md](../06-plan-and-progress/scores.md).
- **Review every miss and log why.** Most misses turn out to be reading and judgment, not knowledge.
- **Practise time management** under timed conditions. Across about 3,000 practice questions I aimed for roughly 45 seconds each, which left time to reread the tricky ones.
- **Keep your notes in one place.** Use them to review and revise, especially in the last few days.
- **On your weak domains, get the concepts right rather than mugging them up.** Aim to understand and remember; mind maps help. Rote memorising doesn't help with scenario questions.

### Exam day

- **Don't expect to see any question you've practised.** I didn't get a single straightforward question. Just keep going.
- **Expect the technical domains to feel hardest.** For me it was Domain 3, Security Architecture and Engineering, and Domain 4, Communication and Network Security. Give them extra review time.
- **Know the check-in routine so it doesn't surprise you.** Earrings, finger rings and bracelets off, and no water bottle allowed, not even a transparent one. None of it affected my exam. Wear minimal jewellery and keep water and snacks for your locker.
- **Protect your sleep**, and keep the last day light: notes and mind maps, no full practice test and no new topics.
- **Find what works for you.** I watched two movies the day before. Not that I'd recommend it. 🙂

Checklists for the last day and the last few hours: [final-day-checklist.md](../02-exam-strategy/final-day-checklist.md).

## What's next

Endorsement is my next step, and I'll share how it goes. Stay tuned. Everything here is free to use, and feel free to reach out.
