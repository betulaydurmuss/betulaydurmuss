<p align="center">
  <img src="assets/banner.svg" alt="Betülay Durmuş, software developer and threat intelligence analyst" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/betulaydurmus/"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=22d3ee" alt="LinkedIn"></a>
  <a href="mailto:betulaydurmuss@icloud.com"><img src="https://img.shields.io/badge/betulaydurmuss@icloud.com-0d1117?style=for-the-badge&logo=icloud&logoColor=22d3ee" alt="Email"></a>
</p>

I'm a software developer and a final-year computer engineering student at Zonguldak Bülent Ecevit University. I write backends in Go and TypeScript, web apps on Node.js, Prisma and PostgreSQL, and cross-platform mobile apps in Flutter, and I like taking a product all the way from the first commit to production. I've built a CV builder, a phishing awareness platform, a training platform and a travel app this way.

The other half of my work is security. As a CTI analyst at Yıldız CTI I track threat actors through OSINT, map their TTPs to MITRE ATT&CK and build the Go tools the team uses to collect data. That background shapes how I write software: two-factor auth, rate limits, audit logs and tenant isolation go in from day one, not after launch.

<br>

## Featured projects

<p align="center">
  <img src="assets/cards/bluenib.svg" alt="bluenib: CV and portfolio builder" width="99%">
</p>
<p align="center">
  <a href="https://github.com/betulaydurmuss/Baitward"><img src="assets/cards/Baitward.svg" alt="Baitward: phishing simulation and awareness training" width="49%"></a>
  <img src="assets/cards/Lumio.svg" alt="Lumio: security and compliance training platform" width="49%">
</p>
<p align="center">
  <a href="https://github.com/betulaydurmuss/portscope"><img src="assets/cards/portscope.svg" alt="portscope: TCP port scanning and exposure grading" width="49%"></a>
  <a href="https://github.com/betulaydurmuss/sealfs"><img src="assets/cards/sealfs.svg" alt="sealfs: file integrity monitoring with a hash-chained journal" width="49%"></a>
</p>
<p align="center">
  <a href="https://github.com/betulaydurmuss/beaconhunt"><img src="assets/cards/beaconhunt.svg" alt="beaconhunt: C2 beacon detection in Zeek and Squid logs" width="49%"></a>
  <a href="https://github.com/betulaydurmuss/authtrail"><img src="assets/cards/authtrail.svg" alt="authtrail: SSH and sudo auth log analysis" width="49%"></a>
</p>

<br>

## Experience

| Role | Where | When |
| :--- | :--- | :--- |
| **Cyber Threat Intelligence Analyst** | Yıldız CTI | Feb 2026 – present |
| **Software Development Intern** | Kobizon PDM | Oct 2026 – present |
| **AI Engineering Intern**, AI Innovators Summer Internship | Microsoft | May – Sep 2026 |
| **Mobile Development Intern** | Ulutek Teknopark | Jul – Aug 2026 |
| **Software Development Intern** | Deepreo Siber Güvenlik | Dec 2025 – Jul 2026 |
| **Student**, penetration testing, reverse engineering, CTI | Siber Vatan | Oct 2024 – present |

**Yıldız CTI.** Research threat actors, attack vectors and new campaigns with OSINT, map attacker TTPs to ATT&CK and analyse IOCs for intelligence reports. I also write the team's collection tooling in Go: Tor-based scrapers, a dark web monitoring panel that scores findings by severity and a Google dork automation tool. They replaced checking sources one by one by hand.

**Kobizon PDM.** Built seven security products here, each one from the first commit to deployment. Three are full platforms in TypeScript: **bluenib**, a CV and portfolio builder with fifteen templates, ATS-readable PDFs and an ATS check; [Baitward](https://github.com/betulaydurmuss/Baitward), authorized phishing simulation and awareness training; and **Lumio**, a compliance training platform with signed certificates. The other four are detection tools in Go with no third-party dependencies, each with a CLI, a live web panel and findings mapped to ATT&CK: [portscope](https://github.com/betulaydurmuss/portscope), [sealfs](https://github.com/betulaydurmuss/sealfs), [beaconhunt](https://github.com/betulaydurmuss/beaconhunt) and [authtrail](https://github.com/betulaydurmuss/authtrail).

**Microsoft.** Built [evtx-triage](https://github.com/betulaydurmuss/evtx-triage) as the program's capstone: a fully local triage assistant for Windows event logs. It parses Hayabusa output, builds a timeline, enriches events and writes short summaries that cite the log lines they rest on. The language and embedding models run on-device through Foundry Local, so log data never leaves the analyst's machine.

**Ulutek Teknopark.** Shipped Flutter features in a Scrum team: client-side auth with tokens kept in secure storage, sorting controls, a local search history, a settings module and pricing validation. GetX, Dio, unit and widget tests.

**Deepreo.** Sole developer of Milo Travel, a trip planning app. Flutter client on Clean Architecture with Firebase, deep links and forced updates; Go backend as a modular monolith with PostgreSQL, JWT and a documented REST contract.

<br>

## Other work

| Project | What it is | Stack |
| :--- | :--- | :--- |
| [evtx-triage](https://github.com/betulaydurmuss/evtx-triage) | Local RAG triage assistant for Hayabusa timelines, every claim cited to a log line | Python · Foundry Local |
| [vantage](https://github.com/betulaydurmuss/vantage) | Website security posture scanner: TLS, headers, CSP, cookies, CORS, DNS, graded A+ to F | JavaScript · React |
| [interactive-scraper](https://github.com/betulaydurmuss/interactive-scraper) | Dark web forum monitoring over Tor with category classification and 0–10 threat scoring | Go · Fiber · PostgreSQL |
| [thor-scraper](https://github.com/betulaydurmuss/thor-scraper) | `.onion` collection over Tor SOCKS5 with headless screenshots and a leak-safe HTTP client | Go · chromedp |
| [argus-eye](https://github.com/betulaydurmuss/argus-eye) | Desktop Google dork tool, 50+ presets across 12 categories | Go · Wails |

<br>

## Stack

<p>
  <img src="https://img.shields.io/badge/Go-0d1117?style=for-the-badge&logo=go&logoColor=00ADD8" alt="Go">
  <img src="https://img.shields.io/badge/TypeScript-0d1117?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript">
  <img src="https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=3776AB" alt="Python">
  <img src="https://img.shields.io/badge/Dart-0d1117?style=for-the-badge&logo=dart&logoColor=0175C2" alt="Dart">
  <img src="https://img.shields.io/badge/SQL-0d1117?style=for-the-badge&logo=postgresql&logoColor=4169E1" alt="SQL">
  <br>
  <img src="https://img.shields.io/badge/Node.js-0d1117?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E" alt="Node.js">
  <img src="https://img.shields.io/badge/Prisma-0d1117?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma">
  <img src="https://img.shields.io/badge/PostgreSQL-0d1117?style=for-the-badge&logo=postgresql&logoColor=4169E1" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Redis-0d1117?style=for-the-badge&logo=redis&logoColor=FF4438" alt="Redis">
  <img src="https://img.shields.io/badge/Flutter-0d1117?style=for-the-badge&logo=flutter&logoColor=02569B" alt="Flutter">
  <img src="https://img.shields.io/badge/Firebase-0d1117?style=for-the-badge&logo=firebase&logoColor=FFCA28" alt="Firebase">
  <br>
  <img src="https://img.shields.io/badge/Docker-0d1117?style=for-the-badge&logo=docker&logoColor=2496ED" alt="Docker">
  <img src="https://img.shields.io/badge/Linux-0d1117?style=for-the-badge&logo=linux&logoColor=FCC624" alt="Linux">
  <img src="https://img.shields.io/badge/Tor-0d1117?style=for-the-badge&logo=torbrowser&logoColor=7D4698" alt="Tor">
  <img src="https://img.shields.io/badge/OpenCTI-0d1117?style=for-the-badge&logoColor=white" alt="OpenCTI">
  <img src="https://img.shields.io/badge/MITRE_ATT%26CK-0d1117?style=for-the-badge&logoColor=white" alt="MITRE ATT&CK">
</p>

## Certifications

Certified Associate Penetration Tester (CAPT) · Junior SOC Analyst (CYBEREXAM) · Cyber Threat Intelligence 101 (arcX) · Cyber Threat Intelligence and Threat Hunting (BTK) · Türkiye Siber Vatan Program, 2025
