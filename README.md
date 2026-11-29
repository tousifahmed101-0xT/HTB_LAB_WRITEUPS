 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:102b20,100:9fef00&height=150&section=header&text=Hack%20The%20Box%20Writeups&fontSize=40&fontColor=9fef00&fontAlignY=55" />

<br>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=17&duration=2500&pause=800&color=9FEF00&center=true&vCenter=true&width=700&lines=Practical+Penetration+Testing;Reconnaissance.+Enumeration.+Exploitation.;Learning+Through+Real-World+Labs;One+Machine.+One+Writeup.+One+Step+Forward." />

<br>

![Platform](https://img.shields.io/badge/Platform-Hack%20The%20Box-9FEF00?style=flat-square&logo=hackthebox&logoColor=black)
![Focus](https://img.shields.io/badge/Focus-Offensive%20Security-102b20?style=flat-square)
![Content](https://img.shields.io/badge/Content-Machine%20Writeups-16213e?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-9FEF00?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-9FEF00?style=flat-square)

</div>

<br>

## Overview

This repository documents my hands-on journey through **Hack The Box (HTB)** machines, focusing on practical penetration testing, vulnerability discovery, and offensive security techniques.

Each writeup represents a machine I have personally worked on, documenting the methodology, commands, tools, observations, and findings encountered throughout the assessment.

The goal is not simply to collect flags, but to understand **how vulnerabilities are discovered, how attack surfaces are explored, and how different security techniques work in practice.**

These notes are written as a practical learning reference, combining technical explanations with real lab experiences rather than relying entirely on theoretical descriptions.

<br>

## Machine Writeups

A growing collection of HTB machine walkthroughs, organized by difficulty and learning focus.

| # | Machine | Difficulty | OS | Primary Focus | Writeup |
|---|---|---|---|---|---|
| 01 | Preignition | 🟢 Very Easy | Linux | Nmap, Web Enumeration, Gobuster, Authentication | [Read Writeup](./HTB_Preignition_Writeup.md) |
| 02 | Explosion | 🟢 Very Easy | Windows | Nmap, xfreerdp, Remote Desktop, Exposed RDP service | [Read Writeup](./HTB_Explosion_Writeup.md) |
| 03 | Coming Soon | - | - | - | - |

> New machines and writeups will be added as the learning journey progresses.

<br>

## Technical Coverage

The repository explores different areas of offensive security through practical machine assessments.

| Category | Techniques & Topics |
|---|---|
| Reconnaissance | Nmap, Host Discovery, Port Scanning |
| Enumeration | Service Detection, Directory Brute-Forcing, Web Enumeration |
| Web Security | Authentication Testing, Hidden Files, Web Application Analysis |
| Linux Security | Linux Services, Permissions, System Enumeration |
| Windows Security | Windows Enumeration, Services, Privilege Escalation |
| Exploitation | Vulnerability Analysis, Initial Access, Exploit Validation |
| Privilege Escalation | Linux and Windows Privilege Escalation |
| Post-Exploitation | System Inspection, Evidence Collection, Flag Retrieval |

<br>

## Standard Methodology

Each machine is approached using a structured penetration-testing workflow.

1. **Reconnaissance** - Identify the target and discover exposed services.
2. **Enumeration** - Investigate open ports, running services, applications, and potential entry points.
3. **Vulnerability Analysis** - Identify weaknesses and evaluate possible attack vectors.
4. **Initial Access** - Validate an appropriate exploitation or authentication attack path.
5. **Privilege Escalation** - Investigate opportunities to obtain higher-level access, where applicable.
6. **Post-Exploitation** - Examine the compromised environment and collect relevant evidence.
7. **Flag Retrieval** - Locate and submit the required flags.
8. **Documentation** - Record commands, findings, screenshots, and lessons learned.

*Not every machine requires every stage. The methodology is adapted according to the target's actual attack surface.*

<br>

## Tools & Technologies

Some of the tools used throughout the practical assessments include:

| Tool | Purpose |
|---|---|
| Nmap | Network scanning and service enumeration |
| Gobuster | Directory and file discovery |
| Feroxbuster | Recursive web content discovery |
| DIRB | Web directory brute-forcing |
| Burp Suite | Web application security testing |
| Nikto | Web server security assessment |
| Netcat | Network connections and service interaction |
| Metasploit | Exploit research and validation |
| Hydra | Authorized authentication testing |
| Linux CLI | System enumeration and investigation |

<br>

## Writeup Structure

Each machine has its own directory containing the relevant documentation and supporting evidence.

```text
HTB-Machine-Writeups/
│
├── README.md
│
├── Preignition/
│   ├── README.md
│   └── screenshots/
│
├── Machine-02/
│   ├── README.md
│   └── screenshots/
│
├── Machine-03/
│   ├── README.md
│   └── screenshots/
│
└── LICENSE
```

### What Each Writeup Contains

- Machine overview and difficulty.
- Target information and attack surface.
- Tools and commands used.
- Step-by-step technical methodology.
- Enumeration results and observations.
- Exploitation process and findings.
- Relevant screenshots and evidence.
- Flags and completion status.
- Key takeaways and security lessons.

<br>

## Learning Philosophy

I believe practical cybersecurity skills develop through experimentation, investigation, documentation, and understanding the reasoning behind each technical step.

This repository reflects that approach.

Rather than documenting only successful commands, the objective is to explain:

- Why a particular tool or command was selected.
- What the results actually reveal.
- How findings influence the next stage.
- What security weaknesses were identified.
- What could be learned from each assessment.

Every machine is an opportunity to improve technical understanding and develop a more structured approach to security assessments.

<br>

## Disclaimer

This repository is intended strictly for educational purposes and authorized cybersecurity training.

All practical exercises are performed within Hack The Box or other explicitly authorized lab environments.

The documented techniques must not be used against systems without proper authorization.

<br>

## License

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

<br>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:102b20,100:9fef00&height=100&section=footer" />

<br>

**Maintained by [Tousif Ahmed](https://github.com/tousifahmed101-0xT)**

*Learning. Breaking. Understanding. Securing.*

</div>
