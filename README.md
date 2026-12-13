# CyberLab
SOC Training

SOC analyst + digital forensics study lab. Based on the [SOC Roadmap 2026](https://github.com/Ak-cybe/soc-roadmap-2026), paired with TryHackMe, LetsDefend, and CyberDefenders.

## Structure
```
Cases/      one folder per project + DFIR-Labs/
Evidence/   raw evidence (git-ignored)
Notes/      TryHackMe notes, certs, weekly log, job hunt
Reports/    finished reports + templates/
Tools/      tool stack, lab setup, Sigma/YARA rules, scripts
```

## Track
- [ ] A: Fast Track (10-12 wks): P01, P02, P03, P07
- [ ] B: Complete Professional (16-20 wks): P01-P07
- [ ] C: Automation-First (20-28 wks): P01-P10
- [ ] D: Elite (28-40 wks): P01-P15
- [ ] + Digital Forensics track (`Cases/DFIR-Labs/`)

## Week 1
- [ ] Accounts: TryHackMe, LetsDefend, CyberDefenders
- [ ] Read Project 01 README
- [ ] LetsDefend onboarding
- [ ] Triage first 10 alerts into `Cases/01-Live-SOC-Monitoring/triage-log.md`

## Progress
| # | Project | Phase | Platform | Status |
| --- | --- | --- | --- | --- |
| 01 | [Live SOC Monitoring](Cases/01-Live-SOC-Monitoring/README.md) | Foundation | LetsDefend | Not started |
| 02 | [Phishing Email Analysis](Cases/02-Phishing-Analysis/README.md) | Foundation | CyberDefenders | Not started |
| 03 | [Incident Response (SIEM)](Cases/03-Incident-Response-SIEM/README.md) | Foundation | TryHackMe | Not started |
| 04 | [Ransomware Forensics](Cases/04-Ransomware-Forensics/README.md) | Foundation | CyberDefenders | Not started |
| 05 | [Threat Hunting](Cases/05-Threat-Hunting/README.md) | Foundation | TryHackMe | Not started |
| 06 | [Detection Engineering](Cases/06-Detection-Engineering/README.md) | Foundation | Home lab | Not started |
| 07 | [Automated Phishing Responder](Cases/07-Automated-Phishing-Responder/README.md) | Automation | Home lab | Not started |
| 08 | [Automated Threat Intel Platform](Cases/08-Threat-Intel-Platform/README.md) | Automation | Home lab | Not started |
| 09 | [AI-Assisted Threat Hunting](Cases/09-AI-Assisted-Threat-Hunting/README.md) | AI & Emerging | Home lab | Not started |
| 10 | [Post-Quantum Cryptography](Cases/10-Post-Quantum-Crypto/README.md) | AI & Emerging | Home lab | Not started |
| 11 | [AD Attack & Defense Lab](Cases/11-AD-Attack-Defense/README.md) | Offensive-Defensive | Home lab | Not started |
| 12 | [Cloud Security Investigation](Cases/12-Cloud-Security-Investigation/README.md) | Offensive-Defensive | AWS + Azure | Not started |
| 13 | [Purple Team Exercise](Cases/13-Purple-Team-Exercise/README.md) | Offensive-Defensive | Home lab | Not started |
| 14 | [Malware Reverse Engineering](Cases/14-Malware-Reverse-Engineering/README.md) | Offensive-Defensive | Isolated VM | Not started |
| 15 | [AI Firewall Rulebase Audit](Cases/15-AI-Firewall-Rulebase-Audit/README.md) | AI Security Automation | Home lab | Not started |
| 16 | [AI Incident Response Pipeline](Cases/16-AI-IR-Pipeline/README.md) | AI Security Automation | Home lab | Not started |
| 17 | [Automated Malware Analysis](Cases/17-Automated-Malware-Analysis/README.md) | AI Security Automation | Home lab | Not started |
| 18 | [SOC Enrichment Micro-SOAR](Cases/18-SOC-Enrichment-Micro-SOAR/README.md) | AI Security Automation | Home lab | Not started |

## Rules
- No evidence, malware, or API keys in git (see `.gitignore`)
- Offensive tools only against lab systems you own
