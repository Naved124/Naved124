<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=190&section=header&text=MD%20Naved%20Raja%20Khan&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=Security%20Researcher%20%C2%B7%20Systems%20Programmer&descSize=18&descAlignY=58" alt="MD Naved Raja Khan: Security Researcher and Systems Programmer" />
</p>

<p align="center">
  <a href="https://navedkhan.dev"><img src="https://img.shields.io/badge/navedkhan.dev-notes-222?style=for-the-badge&logo=hugo&logoColor=white" alt="Notes: navedkhan.dev" /></a>
  <a href="https://navedkhan.dev/portfolio/"><img src="https://img.shields.io/badge/Portfolio-ffb547?style=for-the-badge&logoColor=black" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/md-naved-raja-khan-5102a52a0"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/navedsec"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://orcid.org/0009-0004-0426-2822"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="https://profile.hackthebox.com/profile/019fff3f-1f44-7340-a937-47140f1f94a2"><img src="https://img.shields.io/badge/Hack%20The%20Box-Skilled-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black" alt="Hack The Box: Skilled" /></a>
</p>

## About

I build low-level security tools, then try to break them before anyone else does. Most tools tell you what they catch; I care more about what they miss, so every project ships with that written down.

- B.Tech CSE student, graduating 2027
- Working in **C**, **Go** and **Rust**: eBPF in the Linux kernel, a decompiler, detection engineering
- Practice on Hack The Box (`darkangel79`, Skilled), because the fastest way to find a detection rule's blind spot is to think like the person avoiding it
- Linux daily for ~4 years (Arch + Hyprland)
- **nixpkgs maintainer:** maintain [riffle](https://github.com/NixOS/nixpkgs/search?q=riffle) in NixOS/nixpkgs

## Featured work

### [Tephra](https://github.com/tephrasec/tephra) · [tephrasec.tech](https://tephrasec.tech)
eBPF runtime security for Kubernetes that stays on guard when someone tries to blind it. eBPF programs in the kernel (C) and an agent in Go watch process, file and network activity on every node, tie each event to its pod, and alert through **37 detection rules**, 6 of which can block with BPF LSM. If an attacker kills, freezes or floods the sensor, the kill is still recorded, and while it's blind the kernel refuses the usual next moves. Tested by an attack harness of 22 techniques (**22 of 22** detected on Linux 5.15) and **27 evasion scenarios**, with a published report of what still gets through. **[v0.1.0-rc.1](https://github.com/tephrasec/tephra/releases/tag/v0.1.0-rc.1) is out for testing.** Build log: [day 1](https://navedkhan.dev/notes/building-tephra-day-1/) to [day 8](https://navedkhan.dev/notes/building-tephra-day-8/).

### [Fulgurite](https://github.com/Naved124/fulgurite)
Disassembler and decompiler in Rust whose guesses are **visible, explainable and reversible**: every claim carries a confidence and its evidence, any line can answer "why does it say this?", and a rejected inference stays rejected. Loads ELF and PE, decodes x86-64 and ARM64 (the ARM64 decoder generated from Arm's machine-readable specification), recovers functions and cross-references. Tested against readelf, objdump and llvm-mc, with four fuzz targets.

### [logsift](https://github.com/Naved124/logsift)
Reads web server, Linux auth and AWS CloudTrail logs and rebuilds each attacker's steps as **one timeline**, marking the ones that succeeded. 19 detection rules, Markdown and JSON reports, a `--fail-on` flag for cron or CI. Python standard library only, 45 tests.

### [sentinel-detections](https://github.com/Naved124/sentinel-detections)
KQL detection rules for Microsoft Sentinel, mapped to MITRE ATT&CK, each with a triage playbook and **tests that run on the real Kusto engine** in CI. A rule only counts once its "must fire" and "must not fire" cases pass. [Write-up](https://navedkhan.dev/notes/building-sentinel-detections/)

### [reconforge](https://github.com/Naved124/reconforge)
Scoped recon-to-report tool for authorized pentests. Matches CVEs on **CPE** against NVD with local version-range checks and labels every CVE with a confidence level and reason (`exact-cpe`, `confirmed-range`, `unconfirmed`, `keyword-guess`). Scope guard before every scan, Python standard library only, 108 offline tests. [Write-up](https://navedkhan.dev/notes/reconforge-v0-3/)

## Tools I actually use

<p>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/eBPF-FF6600?style=flat-square&logoColor=white" alt="eBPF" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/KQL%20%2F%20Sentinel-0078D4?style=flat-square&logoColor=white" alt="KQL and Microsoft Sentinel" />
  <img src="https://img.shields.io/badge/Nmap-4682B4?style=flat-square&logoColor=white" alt="Nmap" />
  <img src="https://img.shields.io/badge/Burp%20Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white" alt="Burp Suite" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

## Certifications

- Google Cybersecurity Professional Certificate
- Cybrary: Offensive Security Operations
- Antisyphon Training (BHIS): SOC Core Skills with John Strand
