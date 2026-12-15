<p align="center">
  <a href="https://navedkhan.dev?v=2"><img src="banner.png" alt="Detection by day. Evasion by night. Same author, both sides. The notebook keeps score. MD Naved Raja Khan, security research and systems engineering." /></a>
</p>

<p align="center">
  <a href="https://navedkhan.dev">navedkhan.dev</a> &nbsp;·&nbsp;
  <a href="https://navedkhan.dev/portfolio/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/md-naved-raja-khan-5102a52a0">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://x.com/navedsec">X</a> &nbsp;·&nbsp;
  <a href="https://orcid.org/0009-0004-0426-2822">ORCID</a> &nbsp;·&nbsp;
  <a href="https://profile.hackthebox.com/profile/019fff3f-1f44-7340-a937-47140f1f94a2">Hack The Box</a>
</p>

I build security tools, then try to break them before anyone else does. Every project ships with what it catches **and** what still gets past it.

- **Found** 6 high-severity vulnerabilities in AI model-serving infrastructure (Xinference, BentoML), each reported with a tested proof of concept. In coordinated disclosure; details once the fixes ship.
- **Built** a kernel threat sensor, then attacked it 27 times.
- **Writing** a decompiler that admits when it's guessing.
- **Maintain** a package in nixpkgs, and a member of the NixOS organisation.
- **Practise** on Hack The Box (`darkangel79`, Skilled).
- **Still** an undergraduate: B.Tech CSE, graduating 2027. Open to security engineering, detection and research roles from January 2027.

## Work

### [Tephra](https://github.com/tephrasec/tephra) &nbsp;·&nbsp; [tephrasec.tech](https://tephrasec.tech)
Runtime threat detection for Kubernetes that stays on guard when someone tries to blind it. eBPF in the kernel (C) and an agent in Go tie every event to its pod and run **37 detection rules**, 6 of which can block in the kernel. Kill, freeze or flood the sensor and the kill is still recorded, while the kernel refuses the usual next moves.
**22 of 22** attack techniques detected on Linux 5.15. **4 of 27** evasions still get past, each one written up. [v0.1.0-rc.1](https://github.com/tephrasec/tephra/releases/tag/v0.1.0-rc.1) is out for testing. [Build log](https://navedkhan.dev/notes/#tephra)

### [Fulgurite](https://github.com/Naved124/fulgurite)
A disassembler and decompiler in Rust whose guesses are **visible, explainable and reversible**: every claim carries a confidence and its evidence, any line can answer "why does it say this?", and a rejected inference stays rejected. ELF and PE, x86-64 and ARM64 (the ARM64 decoder generated from Arm's machine-readable specification). Checked against readelf, objdump and llvm-mc, with four fuzz targets.

### [logsift](https://github.com/Naved124/logsift)
Web server, Linux auth and AWS CloudTrail logs in, **one timeline per attacker** out, with the steps that succeeded marked. 19 detections, Markdown and JSON reports, `--fail-on` for cron or CI. Python standard library only, 45 tests.

### [sentinel-detections](https://github.com/Naved124/sentinel-detections)
KQL rules for Microsoft Sentinel, mapped to MITRE ATT&CK, each with a triage playbook. A rule only counts once its "must fire" and "must not fire" tests pass **on the real Kusto engine** in CI. [Write-up](https://navedkhan.dev/notes/building-sentinel-detections/)

### [reconforge](https://github.com/Naved124/reconforge)
Recon to report for authorised pentests, without leaving the scope. CVEs matched on **CPE** against NVD with local version-range checks, each labelled with a confidence and the reason. Scope guard before every scan, nothing exploited automatically, 108 offline tests. [Write-up](https://navedkhan.dev/notes/reconforge-v0-3/)

## Works in

C, Go, Rust, Python, Bash. eBPF, ELF and PE, KQL and Sentinel. Kubernetes, Docker, AWS, Terraform, GitHub Actions. Nmap, Burp Suite.

## Training

Google Cybersecurity Professional Certificate &nbsp;·&nbsp; Cybrary: Offensive Security Operations &nbsp;·&nbsp; Antisyphon Training (BHIS): SOC Core Skills with John Strand
