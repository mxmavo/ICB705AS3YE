# MUSTA LINNA

## a) SecuDream(tm). Cyber security course of my dreams

Outline a cyber security course for me. Never mind the budget.

My idea is a course for people who do many things at same time. In small company there is no red team, blue team and compliance officer. There is one or two IT persons who must do all of it. Monday SOC, tuesday server admin, wednesday python script, thursday explain risk to CEO and friday somebody asks "can we use AI for this, is it safe?"

So this course is for that "multitool" person.

### Big idea

- Rotating hats. Every week student has different role: Attacker, Defender, Builder (python/AI) or Translator (risk, law, talking to boss)
- Own homelab. You build it first day and it grows every week. In the end you have own small SOC at home, not only a badge
- Local AI. Run open models on own computer with python, use them for security work and then try to break them. Data stays in the lab

Only Linux. Debian VMs and open source tools, no Windows. Same systems that run the servers on internet.

Format: 14 weeks. Once a week 4 hours (short talk, long lab, discussion after). About 6 h homework in own lab. Group is 16-20 students working in pairs, one more attacker type and one more defender type, "purple pairs".

### Week 0 - Into the forest

Before any computer, first day is in the forest (Nuuksio). No laptops, phones stay in the bag.

- Reading trails. Nature guide or tracker shows footprints, broken branches, moved stones. What is normal in this forest and what is not. Same as baseline in SOC, you cant find anomaly if you dont know normal
- Hide and seek. Half of group hides and tries to leave no traces, other half tracks them. Then switch. Everybody leaves some trace, same as with logs
- Campfire talk, psychology intro. Why people click links (authority, urgency, curiosity), how attacker thinks, how defender gets tunnel vision and confirmation bias in investigation, stress and alert fatigue
- Back in class, same game on the web. With consent, partner gets only your name and one photo and tries to find you online (OSINT). Then you clean your own footprint. Last discussion what attacker tries to hide (deleted logs, changed timestamps) and what traces always stay

Why: tracking teaches patience and looking at small details. Attacker and defender are both hunters, in forest it is easy to understand without any tool.

### Goals

After the course student can...

1. Run small SOC in own lab. Collect logs, write detection rules, check alerts, write incident report from first alert to lessons learned
2. Do pentest with scope, web app and Linux servers. Write report so developer can fix it and manager can understand it
3. Automate boring stuff with python. Log parsing, IOC check from APIs, wrapping scanners
4. Run local AI models, build own AI helper for security work and test how it can be attacked (prompt injection, data leak, bad model files)
5. Explain security with money and normal words. Know what NIS2, GDPR, EU AI Act and ISO 27001 really want from company

### Agenda

Week 0 is the forest day. Then four parts: build the lab (weeks 1-4), break and defend (5-7), AI (8-10), business side (11-14). Every week also 30 min python "micro tool".

| Week | Theme | Lab | Python |
|---|---|---|---|
| 1 | Start, threats today, build homelab | VirtualBox, Debian 13 VMs (attacker, target, log server), nftables firewall. Ollama on host, not in VM (VirtualBox gives no GPU to VM) | venv, git, jupyter |
| 2 | Python for defenders | read SSH and web logs, find brute force | regex log parser -> json |
| 3 | Network like attacker sees it | nmap, wireshark, zeek | scapy sniffer and port scanner (only own lab network) |
| 4 | Hardening and identity | CIS benchmark for Debian, SSH keys, MFA, sudo and least privilege, PGP, password manager | script that checks local users, sudoers and password policy |
| 5 | Web app security | OWASP top 10, Burp/ZAP against vulnerable shop app | small fuzzer for one form |
| 6 | Linux attack and defence | weak SSH, privilege escalation (SUID, sudo misconfig), hashcat cracking, then detect it with auditd | auth.log and journald -> timeline |
| 7 | SOC week | Wazuh or Elastic, Sigma rules converted with sigma-cli, alert "shift" | IOC enrich with threat intel API |
| 8 | Local AI 1, models on own machine | Ollama, llama.cpp, quantization, how much VRAM for what model, test few small open models. Ollama API has no login, bind it to localhost | python client that summarizes log file with local model |
| 9 | Local AI 2, AI helper for SOC | RAG with MITRE ATT&CK and own runbooks, agent that can query the SIEM, only read-only key | retrieval pipeline + test questions to catch hallucinations |
| 10 | Attack the AI | OWASP top 10 for LLM, prompt injection, data poisoning, malicious model files (pickle), MITRE ATLAS | script that attacks own AI helper automatically |
| 11 | Cloud and DevSecOps | open cloud bucket, secrets in git, IaC scan, SBOM in CI | pre-commit hook that stops secrets + same scan in CI (hook can be skipped with --no-verify) |
| 12 | Incident response and forensics | ransomware case on Linux server, memory forensics with volatility 3 (make symbols for own kernel first), disk timeline | merge timelines from many sources |
| 13 | GRC for humans | NIS2, GDPR, AI Act, ISO 27001, risk register, ransomware tabletop | risk calculator, finding -> euros |
| 14 | Final | 24h purple CTF and demo day | show your best tool |

### Exercises

Every exercise has technical part and talking part. I think most problems happen in handover, not on the keyboard.

- Weekly lab + writeup. Hack the target, write short blog post how to fix it (like this github)
- Python micro tool every week, 50-150 lines. In the end about 12 tools in own github toolkit
- Purple pairs. Partner attacks your lab, you must find it in SIEM in 30 min
- SOC shift simulation. 2 h "night shift", real and fake alerts mixed, escalation call, handover note for morning shift
- Ransomware tabletop, roleplay. Students are CEO, IT boss, lawyer, journalist and NIS2 authority. Teacher drops new problem every 10 min
- Break the bot. Group gets other group's local AI helper. Try to make it leak planted secret or run a tool it should not
- Poisoned model hunt. 5 downloaded model files, one has malicious code. Find it and explain why safetensors format is better
- Explain to grandma. 2 min explanation of the week's attack without jargon, others vote
- Failure museum. Everybody brings one real public breach and the one decision that would have stopped it
- Weekly mini CTF. 5 flags, leaderboard, streak bonus (stolen from tryhackme)
- 24h purple CTF. Morning jeopardy, afternoon king of the hill, night defend own network

Final project: "SOC in a box". Pair builds homelab that collects logs, detects at least 5 ATT&CK techniques and has local AI helper that explains alerts and writes draft incident report. All offline. On demo day another pair attacks it, then you present system and fixes to "the board" (visitors from companies).

### Frameworks

Not many frameworks but used properly.

- MITRE ATT&CK - common language for attacks, every lab tagged with techniques
- MITRE ATLAS - same idea but attacks against AI, week 10
- MITRE D3FEND - defence side, every attack in writeup has also defence
- OWASP Top 10 and OWASP Top 10 for LLM apps - weeks 5 and 10
- Cyber Kill Chain and Pyramid of Pain - where to stop attack, which indicators hurt attacker most
- Sigma - detection rules that work in many SIEMs
- NIST CSF 2.0 and CIS Controls - big picture and priority list
- ECSF (ENISA European Cybersecurity Skills Framework) - role profiles, student maps own skills at start and end
- FAIR - risk in money
- NIS2, GDPR, EU AI Act, ISO 27001

Wouldnt-it-be-nice frameworks, these I made up:

- Skill passport. Radar chart for every student, four hats + ECSF roles, updates every week from lab results. You see where you are multitool and where still only one blade
- Attack-to-euro translator. One page: technical finding -> which business process -> possible loss -> cost of fix -> one sentence for the board
- AI trust ladder. Checklist when AI can only suggest, when it can make draft, when it can do action alone. Depends how sensitive data is, can you undo the action and how well it was tested

### Visitors, trips, events

Visitors

- Incident responder who did real ransomware case, hour by hour, also the mistakes
- Someone from NCSC-FI (Traficom), what they see and what NIS2 reporting means in practice
- Former attacker now defender, how targets are really picked
- ML engineer who runs open models in production. Hardware, costs, what breaks
- Lawyer, GDPR fines, liability, AI Act
- Journalist who "interviews" us in the tabletop like breach is real
- CISO from small company who is whole security team alone, how to prioritise with no money

### Why like this

- Forest first. Baseline and anomaly is easiest to understand without computer, and psychology is half of security
- Multipurpose role is reality. Most companies are too small for specialist teams
- Only Linux. Servers, firewalls and security tools run on Linux, everything is open so you can see how it works. Same as Tero Karvinen's course (Debian in VirtualBox)
- Local AI because of data. Logs and incident details should not go to cloud chatbot. Local model keeps data inside, fits GDPR/NIS2 thinking. Also you learn how AI works inside
- Who builds the bot should know how to break it. Companies add AI assistants faster than they secure them
- Python as glue, not computer science. Small useful tools every week
- Homelab teaches troubleshooting. In ready rooms everything just works
- Talking practised as seriously as hacking. Breaches are lost in meetings too
- For me: I always wanted a course where hacker, analyst, developer and lawyer sit in same room and solve same incident together

Links: https://www.coursera.org/professional-certificates/ibm-cybersecurity-analyst , https://tryhackme.com/ , https://terokarvinen.com/cyber-security/
