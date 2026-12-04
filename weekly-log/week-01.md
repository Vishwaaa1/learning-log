# Week 1 (30 Nov - 6 Dec 2026): Setup + networking intro

**Target:** GitHub account with a learning-log repo, TryHackMe account, start Pre Security (networking intro), pick 3 news sources, start the 20-minute daily news habit.

**News sources:** tl;dr sec (weekly security digest), Simon Willison's blog (AI news, prompt injection), The Hacker News (security news)

---

## Day 1 - Mon 30 Nov

**Done**
- [x] GitHub account created
- [x] learning-log repo created with README
- [x] TryHackMe account created
- [x] Pre Security path started: completed a hands-on lab in Computer Fundamentals (rebuilt a workstation from a breach scene)
- [x] 3 daily news sources chosen and first 20 minutes read

**What I learned**
1. TryHackMe lab: I rebuilt a computer from recovered parts by connecting simulated components to the motherboard, booted it, and found and emailed the evidence file. Lesson: you need to know what each part does and which parts belong.
2. AI is a large part of today's world. Cybersecurity has existed for decades, but automation means more attacks run by scripts. A recent Check Point server campaign was suspected to be AI-driven (suspected, not confirmed).
3. LLMjacking: stealing access to someone's AI service or API keys so the attacker's usage runs on the victim's bill.
4. Attackers are using AI and automation to work faster and at larger scale. Defenders use AI too.
5. CISA added four exploited flaws to its KEV list (KEV = being exploited right now, so patch first):
   - Synology DSM: the operating system for Synology network storage devices
   - BerriAI LiteLLM: connects applications to different AI models (shows AI tooling is now a target)
   - Apache Axis: helps applications communicate with each other (CVSS 9.8: unauthenticated remote code execution)
   - REDCap: collects and manages research data (CVSS 9.8: unauthenticated remote code execution)

**Questions / blockers**
- Which room was the breach-scene lab? Add the room name here.

---

## Day 2 - Tue 1 Dec

**Done**
- [x] TryHackMe: Operating Systems intro and its hands-on labs (Section 3, Operating Systems Basics)
- [x] News read

**What I learned**
1. Finished the Operating Systems intro and its labs on TryHackMe.
2. News: a Docker sandbox flaw let a malicious AI agent steal API keys. (To follow up: what exactly was the flaw, and how can it be prevented?)
3. 

**Questions / blockers**
- Add one or two key things from the OS labs here in my own words.

---

## Day 3 - Wed 2 Dec

**Done**
- [x] TryHackMe: "What is Networking?" (Section 5)
- [x] News read
- [x] Glossary: added the Django CVEs (no new networking terms today)

**What I learned**
1. Completed "What is Networking?". The remaining Network Fundamentals rooms are for tomorrow.
2. News: [New Django4Shell Vulnerability Enables Django RCE via GeoDjango Form Validation](https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html) (The Hacker News). Three related CVEs show how one weak spot can take several fixes:
   - CVE-2026-15307: the initial vulnerability. Could let attackers write files on the server through GeoDjango raster parsing.
   - CVE-2026-87890: an incomplete fix. Addressed the earlier issue but left another weakness that could enable SSRF.
   - CVE-2026-124827 (Django4Shell): critical. Found another weakness in the RasterField assignment process, potentially allowing arbitrary file writes and RCE.
3. My takeaway: role-based access control is needed, because this could only be done by authorized users and not just anyone.

**Follow-up (from review)**
- For the first CVE, sources say the attacker needed a staff account with view permission. So roles were already in place, and a low-privilege account was still enough to reach RCE. Lesson: roles are not enough on their own. Also use least privilege, patch quickly, and treat all input as untrusted, even from logged-in users.
- Still to verify for Django4Shell itself: what access does the attacker need?

**Questions / blockers**
- 

---

## Day 4 - Thu 3 Dec

**Done**
- [x] TryHackMe: Intro to LAN, worked on LAN topologies (Section 5, Network Fundamentals)
- [ ] News: not read today
- [ ] Networking terms in cheatsheets/glossary.md: moved to Day 5

**What I learned**
1. Worked through the Intro to LAN room, focusing on LAN topologies.
2. 
3. 

**Questions / blockers**
- Add 2-3 points in my own words: which topologies the room covered and how they differ.
- Missed the daily news today. Catch up with a 20-minute read tomorrow.

---

## Day 5 - Fri 4 Dec

**Done**
- [x] TryHackMe: OSI Model fundamentals (Section 5, Network Fundamentals)
- [x] News read
- [ ] Networking terms (LAN, topologies, OSI layers) in cheatsheets/glossary.md: still to do

**What I learned**
1. Learned the fundamentals of the OSI model.
2. News: GitHub Commit History Exposes 80,409 Espionage Commands From Chinese-Speaking Hackers (The Hacker News). The backdoors involved were GitDoor and GraphDoor.
3. My takeaway: organizations should not blindly trust traffic just because it comes from legitimate services like GitHub or GitLab. They should monitor unusual communication patterns, investigate suspicious processes and keep systems patched.

**Follow-up (from review)**
- GitDoor and GraphDoor are the names of the two backdoors. The technique is abusing trusted cloud services (GitHub, SharePoint, Ably) as command-and-control (C2) channels so the traffic blends in.
- Kaspersky saw overlaps with Chinese-speaking threat groups but stopped short of definitive attribution. Use "suspected" in my notes.
- Still to verify: the 80,409 figure and exactly how commit history was used. I could not confirm that number.

**Questions / blockers**
- Write the 7 OSI layers in order and one line on what each does, in my own words.

---

## Sunday review (6 Dec)

- Labs done:
- Write-ups:
- What went well:
- What to change next week:
