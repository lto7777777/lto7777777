<img src="assets/banner.svg" alt="Pham Huu Minh / lto7777777 — AI enthusiast, AI security" width="100%">

AI enthusiast. Cyber security graduate from USTH in Hanoi, now interning on EV security at
VinFast. Beginner at malware analysis and bug bounty, and I'd rather write that down than
oversell it.

<details>
<summary><b>Security advisories</b> &nbsp;—&nbsp; 1 published CVE, 7.3 High in Canonical LXD</summary>

<br>

| CVE | Component | Class | Severity | Status |
|---|---|---|---|---|
| [CVE-2026-140085](https://github.com/canonical/lxd/security/advisories/GHSA-mm7v-2mcg-5fjg) | Canonical LXD 6.10 < 6.10.2 | CWE-427 uncontrolled search path | CVSS 4.0 — **7.3 High** | Published 1 Dec 2026 |

Local privilege escalation to root in LXD. The LXD snap exports `HOME=/tmp/`, and the run-host
wrapper never resets it before invoking host commands. The root-run `pro` client therefore loads
a Python per-user site directory out of world-writable `/tmp`, so any local user can get code
execution as root. Assigned by Canonical as CNA. Credited reporter.

</details>

<details>
<summary><b>Research</b> &nbsp;—&nbsp; 3 papers, Best Paper at IEEE RIVF 2026</summary>

<br>

- **When Benign Software Looks Malicious: Software-Group-Disjoint Evaluation of Static Infostealer Triage** — **Best Paper Award**, IEEE RIVF 2026
- **When Benign Sampling Manufactures Temporal Collapse in Malicious-Package Detection** — *accepted*, EAI INISCOM 2027 (Springer LNICST)
- **SecEvalBench: A Reproducible Audit of Protocol-Induced Performance Gaps in Security-ML** — *under review*, ICCIES 2027 (Springer)

What I keep coming back to is whether a security result is actually real. A detector can score
beautifully on a random split and fall apart the moment you split it by publisher instead. A
finding can look exploitable right up until you check whether the code is reachable at all.
I've been wrong in both directions, which is roughly why it interests me.

</details>

<details>
<summary><b>What I'm building</b> &nbsp;—&nbsp; MalScope, SecEvalBench, GraphGuard</summary>

<br>

**MalScope** — two-stage static malware analysis. Stage 1 is a calibrated LightGBM infostealer
triage over PE indicators (ROC-AUC 0.977 ± 0.012; 76% recall at ≤1% FPR). Stage 2 classifies
IoT ELF malware families from Ghidra P-code IR through a 3-layer Graph Attention Network
(macro-F1 0.696 over 9 families and 4 architectures, CUBE-MALIOT-2021). This was my bachelor's
thesis; it scored 16.8/20, the highest in that defense session.

**SecEvalBench** — a leakage and drift auditor for security-ML detectors, calibrated against
synthetic corpora with known inflation before being pointed at anything real. Across 5,104 PyPI
packages and 5,149 Windows PE binaries, near-duplicate leakage inflates macro-F1 by +0.031 and
+0.017. An apparent 0.37 temporal collapse turned out to be confounded by class balance. With the
test set and training size fixed, changing only the malware share in training moves macro-F1 from
0.58 to 0.84, while ROC-AUC barely moves. Reports the significance test that disagrees, too.

**GraphGuard** — malicious PyPI package detection under three progressively realistic protocols
(random stratified, temporal, family-holdout) to measure how far random splits overstate accuracy.
Packages are parsed, never executed. Includes an adversarial module measuring evasion under
behaviour-preserving obfuscation.

</details>

<details>
<summary><b>Bug bounty & CTF</b> &nbsp;—&nbsp; 5 HackerOne reports, 150+ challenges</summary>

<br>

Beginner, and the record says so. Five reports to the Vercel and Netflix programmes on
HackerOne: four closed as duplicates of earlier valid findings, one as informative. Two of
those duplicates were filed within 7–12 days of the original report, which stung a bit.

What they were: bearer-token exfiltration via repository-controlled Turborepo remote-cache
configuration; secret leakage through CLI arguments exposed in the OS process table; a missing
scope guard on an agent tool allowing profile reads outside the conversation scope; and a
Host-header canonicalization bypass in Netflix Zuul's untrusted-proxy-header handler.

All four came out of a semantic code-review tool I built that reads source and reasons about
trust boundaries. The work now is calibration. Precision matters more than recall when a false
finding costs a triager their afternoon.

**150+ challenges** solved on picoCTF, which CMU renamed CyLab Security Academy in May 2026,
across web, reverse engineering, forensics and binary exploitation.

</details>

<details>
<summary><b>Experience</b> &nbsp;—&nbsp; VinFast, Viettel Networks, FPT Securities</summary>

<br>

**Security Intern** — VinFast, EV security *(Dec 2026 – present)*  
In-vehicle AI assistant security: assessing the AI assistant embedded in the vehicle, where a
natural-language interface reaches vehicle functions and connected services. Plus penetration
testing and vulnerability assessment against in-scope systems.

**Security Research Intern** — Viettel Networks, IT Department *(Feb–Jun 2026)*  
Active Directory attack and defense in lab: Kerberoasting, AS-REP roasting, DCSync, DCShadow,
Golden/Silver Ticket, ACL abuse, delegation. BloodHound, Rubeus, Impacket, Mimikatz, Cobalt Strike.
Defensive side: tiered admin, LAPS, Protected Users, Authentication Silos, event-log signals.

**IT Network & Infrastructure Intern** — FPT Securities (FPTS) *(Nov 2025–Feb 2026)*  
Core networking and network security, virtualized networking, VLAN segmentation, ACL, VPN, AAA.
Performance evaluation: Excellent.

</details>

<details>
<summary><b>Toolbox &amp; certifications</b></summary>

<br>

`Python` `C` `Bash` · `Ghidra` `Burp Suite` `Wireshark` `BloodHound` `Cobalt Strike` ·
`PyTorch` `LightGBM` `PyTorch Geometric` · `Kali` `Docker` `FastAPI`

Certified in Red Team Ops (Zero-Point Security, 2025), plus Google's Cybersecurity Professional
Certificate and AI Essentials. I speak Vietnamese natively, English at TOEIC 880, enough French
to order lunch (A2), and I'm working on Korean.

</details>

---

[huuminh02468@gmail.com](mailto:huuminh02468@gmail.com) · [LinkedIn](https://linkedin.com/in/phamhuuminh)

<sub>Most of my public repos here are coursework from the AI20K programme. The research lives in private repos until the papers are out.</sub>
