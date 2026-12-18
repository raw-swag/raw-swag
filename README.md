<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050A14,50:0B3A4A,100:00D9FF&height=220&section=header&text=SAUGAT%20RAUNIYAR&fontSize=54&fontColor=E6F7FB&fontAlignY=36&desc=BUILD.%20BREAK.%20UNDERSTAND.%20SHIP.&descAlignY=58&descSize=18&descColor=00D9FF&animation=fadeIn" alt="Saugat Rauniyar - Build. Break. Understand. Ship." width="100%" />

<a href="https://saugatrauniyar.com.np"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=00D9FF&center=true&vCenter=true&width=640&height=40&lines=Full-Stack+Developer;Applied+AI+Builder;Cybersecurity+Explorer;Systems+Engineer;Building+Solutions+to+Real-World+Problems" alt="Full-Stack Developer, Applied AI Builder, Cybersecurity Explorer, Systems Engineer" /></a>

**I like building useful things, breaking them, and figuring out how to make them better.**

<a href="https://www.saugatrauniyar.com.np/"><img src="https://img.shields.io/badge/PORTFOLIO-050A14?style=for-the-badge&logo=vercel&logoColor=00D9FF" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/saugat-rauniyar/"><img src="https://img.shields.io/badge/LINKEDIN-050A14?style=for-the-badge&logo=linkedin&logoColor=00D9FF" alt="LinkedIn" /></a>
<a href="mailto:saugat.rauniyar.work@gmail.com"><img src="https://img.shields.io/badge/EMAIL-050A14?style=for-the-badge&logo=gmail&logoColor=00D9FF" alt="Email" /></a>
<a href="https://instagram.com/rauniyarsaugat"><img src="https://img.shields.io/badge/INSTAGRAM-050A14?style=for-the-badge&logo=instagram&logoColor=00D9FF" alt="Instagram" /></a>

<sub>[`> MISSIONS`](#featured-missions) · [`> ARCHITECTURE`](#under-the-hood) · [`> ARSENAL`](#technical-arsenal) · [`> SIDE QUESTS`](#side-quests) · [`> SIGNAL`](#hidden-transmission)</sub>

</div>

---

## Identity

```console
saugat@raw-swag:~$ whoami
saugat-rauniyar  //  full-stack developer · AI builder · security explorer

saugat@raw-swag:~$ cat education.txt
B.E. Computer Science & Engineering
Siddaganga Institute of Technology, Tumakuru
2025 - 2029  ·  CGPA 9.5 / 10

saugat@raw-swag:~$ tail achievements.log
[2026]  SecLeaf CTF ......... 2nd place · 7,407 pts · team Merp Era
[2026]  HackaFest ........... 3rd place · 50+ teams · Impostr
[2026]  TECHASHY 2.0 ........ IIIT Kottayam · Lucerna · team Aether

saugat@raw-swag:~$ cat philosophy.txt
I don't build tutorial projects. I build things for problems I can see around me.

saugat@raw-swag:~$ cat current-focus.txt
DORMEX  ·  ServeFlow  ·  SysForge

saugat@raw-swag:~$ _
```

## Achievement Board

| Result | Event | Details |
|:--|:--|:--|
| ![2nd](https://img.shields.io/badge/2ND%20PLACE-F59E0B?style=for-the-badge&labelColor=050A14) | **SecLeaf CTF 2026** | 7,407 points · Team Merp Era |
| ![3rd](https://img.shields.io/badge/3RD%20PLACE-F59E0B?style=for-the-badge&labelColor=050A14) | **HackaFest 2026** | Among 50+ teams · Project: [Impostr](https://github.com/raw-swag/Impostr) |
| ![Built](https://img.shields.io/badge/TEAM%20AETHER-14B8A6?style=flat-square&labelColor=050A14) | **TECHASHY 2.0** | IIIT Kottayam · Project: Lucerna · Team Aether |

---

## Featured Missions

### DORMEX
![status](https://img.shields.io/badge/STATUS-IN%20DEVELOPMENT-00D9FF?style=flat-square&labelColor=050A14)

> **What:** Smart hostel allocation and management platform for college students.
> **Problem:** Hostel seat allotment has to be fair (priority-based) and stay correct when many students choose at the same time.
> **Built with:** PostgreSQL · role-based access (6 roles) · floor-plan seat picker
> **The hard part:** Priority-based allocation where the *database*, not the UI, guarantees no seat or student is ever allocated twice. [Architecture below](#dormex-no-double-booking).

### Impostr
![status](https://img.shields.io/badge/STATUS-HACKATHON%20BUILD-14B8A6?style=flat-square&labelColor=050A14) ![result](https://img.shields.io/badge/HACKAFEST%202026-3RD%20OF%2050%2B-F59E0B?style=flat-square&labelColor=050A14) ![team](https://img.shields.io/badge/TEAM%20PROJECT-050A14?style=flat-square)

> **What:** Autonomous cyber threat intelligence and domain forensics engine.
> **Problem:** A suspicious link takes minutes of manual WHOIS, DNS, certificate and blocklist lookups to judge.
> **Built with:** Node.js · Express · D3.js · Puppeteer · Chrome extension (Manifest V3) · Claude / Gemini / Ollama
> **The hard part:** A concurrent multi-probe pipeline feeding a calibrated 0-100 risk score, with brand-impersonation detection (typosquat, combosquat, homoglyph) and an infrastructure graph. [Architecture below](#impostr-from-url-to-verdict).
> **Repo:** [raw-swag/Impostr](https://github.com/raw-swag/Impostr) · Write-up: [From URL to Verdict](#writing)

### Lucerna
![status](https://img.shields.io/badge/STATUS-HACKATHON%20PROTOTYPE-14B8A6?style=flat-square&labelColor=050A14) ![event](https://img.shields.io/badge/TECHASHY%202.0-IIIT%20KOTTAYAM-050A14?style=flat-square)

> **What:** AI-assisted diagnostic workstation for radiology, built with Team Aether.
> **Problem:** Radiologists work through large imaging queues; a model that supports the read can save attention, as long as a human makes the call.
> **Built with:** Google MedGemma 4B-IT · medical imaging workflow
> **The hard part:** A clinician-in-the-loop design, where the model assists and the clinician decides. Hackathon prototype: no clinical validation or deployment is claimed.

### CertiFlow
![status](https://img.shields.io/badge/STATUS-v1.0.0%20RELEASED-14B8A6?style=flat-square&labelColor=050A14) ![platform](https://img.shields.io/badge/PLATFORM-WINDOWS-050A14?style=flat-square&logo=windows&logoColor=00D9FF)

> **What:** Local-first Windows desktop app that bulk-generates personalized PDF certificates and emails them via Gmail SMTP.
> **Problem:** Event organizers hand-edit hundreds of certificates and send them one by one.
> **Built with:** Electron 33 · React 18 · TypeScript · Tailwind · pdf-lib
> **The hard part:** Offline PDF generation, a visual template editor, Excel/CSV import with auto-mapping, and a throttled email queue (pause, resume, retry failed, never resend delivered). Gmail credentials are encrypted locally with Electron `safeStorage`.
> **Repo:** [raw-swag/certiflow](https://github.com/raw-swag/certiflow) · *Formerly shown here as "LoopAngan Certificate Generator".*

### DrainGuard
![status](https://img.shields.io/badge/STATUS-HACKATHON%20BUILD-14B8A6?style=flat-square&labelColor=050A14) ![event](https://img.shields.io/badge/CORE2CODE%202K26-IEEE%20SIT-050A14?style=flat-square)

> **What:** Explainable, sensor-free urban waterlogging risk and resilient routing platform. Demo city: Tumakuru.
> **Problem:** Commuters learn a road is flooded only after they are stuck on it, and desilting crews react to complaints in arrival order.
> **Built with:** Next.js 14 · TypeScript · Supabase PostgreSQL · Leaflet · Turf.js · Open-Meteo · Gemini vision
> **The hard part:** A deterministic, auditable 0-100 corridor risk score (rainfall, terrain, history, citizen reports) with a visible evidence trail, plus a transparent heuristic fallback when the vision API is unavailable.
> **Repo:** [raw-swag/DrainGuard](https://github.com/raw-swag/DrainGuard)

---

## Under the Hood

### Impostr: from URL to verdict

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0B1F2A','primaryBorderColor':'#00D9FF','primaryTextColor':'#E6F7FB','lineColor':'#14B8A6','secondaryColor':'#0B3A4A','tertiaryColor':'#050A14','fontFamily':'monospace'}}}%%
flowchart LR
    IN(["Suspicious URL / domain"]) --> API["Express API gateway"]
    API --> PIPE{{"Concurrent scan pipeline"}}
    PIPE --> P1["DNS · WHOIS · RDAP"]
    PIPE --> P2["crt.sh CT logs + subdomains"]
    PIPE --> P3["Security headers audit"]
    PIPE --> P4["DOM + password-form analysis"]
    PIPE --> P5["Wayback Jaccard diff"]
    PIPE --> P6["Threat feeds: URLhaus · PhishTank · OpenPhish"]
    PIPE --> P7["Puppeteer worker: visual diff"]
    P1 & P3 & P4 & P5 & P6 & P7 --> H["Heuristic engine: risk score 0-100"]
    P2 --> H
    P2 --> G(["D3 infrastructure graph"])
    H --> X["AI explainer: Claude, Gemini, Ollama, template"]
    H --> V(["Verdict + case file"])
    X --> V
```

<details>
<summary><b>Scoring model and explainer tiers</b></summary>
<br>

- **Hygiene vs. active threat.** Missing SPF/DMARC costs a few points; impersonation, typosquatting, hidden credential fields and blocklist hits cost heavily. A page that passes 3+ security headers earns a small credit.
- **Conditional tagging.** `PHISHING` is reserved for active spoofing or threat-feed matches. Other low scores become `SUSPICIOUS` or `HIGH RISK`.
- **Brand impersonation.** Edit-distance typosquats, brand+keyword combosquats, and IDN/punycode homoglyphs, checked against 100+ brand domains.
- **Four-tier explainer.** Claude, then Gemini, then local Ollama, then a deterministic template, so a verdict always has a written explanation.
- **Client isolation.** Cases are scoped by a per-device client ID; another client's case returns 404.

</details>

### DORMEX: no double-booking

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0B1F2A','primaryBorderColor':'#00D9FF','primaryTextColor':'#E6F7FB','lineColor':'#14B8A6','secondaryColor':'#0B3A4A','tertiaryColor':'#050A14','fontFamily':'monospace'}}}%%
flowchart TD
    A(["Student confirms a seat"]) --> B["Server-side validation<br/>server clock decides; client time and priority are untrusted"]
    B --> C{{"PostgreSQL write"}}
    subgraph IDX["Partial unique indexes on current allocations"]
        I1["One per seat per cycle"]
        I2["One per student per cycle"]
        I3["One active turn per pool"]
    end
    C --> IDX
    IDX -->|"no conflict"| OK(["Allocation committed"])
    IDX -.->|"constraint violated"| R(["Rejected by the database, not the UI"])
```

<details>
<summary><b>Why the database enforces it</b></summary>
<br>

UI checks and server checks can both pass for two students who click at the same instant. Only a constraint inside PostgreSQL is atomic with the write, so uniqueness is declared as partial unique indexes over *current* allocation rows. Whichever transaction commits second is rejected by the database itself, and history rows stay untouched because the index ignores non-current allocations.

</details>

---

## Technical Arsenal

| | |
|:--|:--|
| **Languages** | <img src="https://skillicons.dev/icons?i=ts,js,py,java,c,cpp&theme=dark" alt="TypeScript, JavaScript, Python, Java, C, C++" height="38" /> |
| **Frontend** | <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,vite&theme=dark" alt="React, Next.js, Tailwind, Vite" height="38" /> |
| **Backend & data** | <img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,postgres,supabase,firebase&theme=dark" alt="Node.js, Express, FastAPI, PostgreSQL, Supabase, Firebase" height="38" /> |
| **Desktop & tools** | <img src="https://skillicons.dev/icons?i=electron,git,figma,vercel&theme=dark" alt="Electron, Git, Figma, Vercel" height="38" /> |
| **AI** | `LLM integration` `Prompt engineering` `MedGemma` `Gemini` `Claude API` |
| **Security** | `Threat intelligence` `WHOIS / DNS / SSL` `API security` `CTFs` |

<details>
<summary><b>Full breakdown</b></summary>
<br>

| Domain | Tools |
|:--|:--|
| **Languages** | C, C++, Java, Python, JavaScript, TypeScript, SQL |
| **Frontend** | React, Next.js, React Native (Expo), Tailwind CSS, HTML5, CSS3 |
| **Backend** | Node.js, Express, FastAPI, PHP |
| **Databases** | PostgreSQL, MySQL, Firebase |
| **AI** | Generative AI, LLM integration, prompt engineering, OpenCV, OCR |
| **Security** | API security, threat-intel APIs, WHOIS/DNS/SSL analysis, CTFs |
| **Tools** | Electron, pdf-lib, Git, Figma |

</details>

---

## Side Quests

- **[ServeFlow](https://github.com/raw-swag/serveflow)** · Multi-tenant restaurant management SaaS (QR ordering, kitchen display, GST billing). *Early stage: detailed architecture docs and monorepo scaffold.* · `Next.js` `NestJS` `PostgreSQL`
- **[Echoes](https://github.com/raw-swag/Echoes)** · Browser psychological sci-fi puzzle-platformer where your past actions replay as tools in the present. Custom game engine. · `React` `TypeScript` `Vite`
- **[SysForge](https://github.com/raw-swag/sysforge)** · Interactive system design and distributed systems learning platform, shipped as a single page. · `HTML` `Tailwind` `JavaScript`
- **TaskBuddy** · Student attendance and productivity tracker. · `React Native` `Firebase` `Redux Toolkit`
- **CyberDNA** · Hackathon demo: URL scanning, email analysis, QR decoding, in-browser OCR. · `HTML` `React`
- **[Capital Marketing](https://capitalmarketingnp.com)** · Live corporate gifting website for a Nepal-based client. · `HTML` `CSS` `JavaScript`
- **[ShubhLabh Construction](https://shubhlabhconstruction.com.np)** · Live company website with service showcase and lead capture. · `HTML` `CSS` `JavaScript`

---

## Writing

**[From URL to Verdict: Constructing a Multi-Vector Web Threat Forensics Engine](https://medium.com/@saugat.rauniyar.work/from-url-to-verdict-constructing-a-multi-vector-web-threat-forensics-engine-c9eb4722d352?sharedUserId=saugat.rauniyar.work)**
A deep dive into the architecture and design decisions behind Impostr.

## Certifications

| Certification | Issuer | Year |
|:--|:--|:-:|
| API Security | APIsec University | 2026 |
| Claude Code in Action | Anthropic | 2026 |
| Prompt Engineering | Infosys Springboard | 2026 |
| Getting Started with AI on Jetson Nano | NVIDIA | 2025 |
| Generative AI Literacy | NASSCOM FutureSkills Prime | 2025 |

---

## Hidden Transmission

<details>
<summary><b>CLASSIFIED SIGNAL: intercepted, encoded, unread</b></summary>
<br>

Since I like CTFs, here is one for you. Decode it.

```bash
echo 'U2VjTGVhZnt5b3VfcmVhZF90aGVfc291cmNlX25pY2V9' | base64 -d
```

</details>

<div align="center">

<br>

*"I don't build tutorial projects. I build things for problems I can see around me."*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00D9FF,50:0B3A4A,100:050A14&height=100&section=footer" alt="" width="100%" />

</div>
