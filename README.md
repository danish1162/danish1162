# Muhammad Nadeem Danish

**Security Researcher** | Firmware & IoT Vulnerability Research | Coordinated Disclosure with DHS CISA

Independent security researcher focused on finding and responsibly disclosing critical vulnerabilities in embedded systems, 5G CPE routers, and network infrastructure firmware. All research is performed on personally owned hardware, coordinated through CERT/CC and DHS CISA ICS.

---

## CISA ICS Advisory

> **[ICSA-26-351-08: Tozed Kangwei ZLT X300 5G CPE Router](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-08)**
> Published December 17, 2026 by the Cybersecurity and Infrastructure Security Agency (DHS CISA)
>
> *"Muhammad Nadeem Danish reported this vulnerability to CISA"*
>
> **CVE-2026-147761** &mdash; OS Command Injection (CWE-78) &mdash; CVSS v4.0 **9.4 Critical** / v3.1 **8.8 High**
> Sectors: Communications, Critical Manufacturing &mdash; Deployment: Worldwide

---

## Published CVEs

| CVE ID | Device | Vulnerability | Severity | Source |
|--------|--------|---------------|----------|--------|
| [CVE-2026-147761](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-08) | Tozed ZLT X300 5G CPE | TR-069 OS Command Injection (CWE-78) | **CVSS 9.4 Critical** | **CISA ICS** |
| [CVE-2026-108576](https://www.cve.org/CVERecord?id=CVE-2026-108576) | Tozed ZLT X300 5G CPE | TR-069 OS Command Injection (CWE-78) | **CVSS 10.0 Critical** | VulDB / NVD |

*7 additional CVEs under MITRE CNA-LR review across 3 devices (Tozed X32U, Huawei Balong, Wewins M126G). IDs will be listed upon assignment.*

---

## Government Coordination

| Agency | Case | Device | Outcome |
|--------|------|--------|---------|
| **DHS CISA ICS** | [ICSA-26-351-08](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-08) | Tozed ZLT X300 | **Published** &mdash; CVE-2026-147761 assigned by CISA |
| **CERT/CC** | [VU#138275](https://kb.cert.org/vince/comm/case/4057/) | Tozed ZLT X300 | Coordinated &mdash; migrated to CISA for publication |
| **CERT/CC** | VRF#26-10-YBSTV | Tozed ZLT X32U | Active &mdash; 5 vulnerabilities under coordination |
| **MITRE CNA-LR** | 7 CAN tracking numbers | X32U, Balong, M126G | Under review &mdash; CVE assignment pending |

---

## Research Focus

- **CPE Router Firmware** &mdash; ZTE, Tozed, Nokia, Linksys, Huawei
- **Vulnerability Classes** &mdash; OS Command Injection, Authorization Bypass, Credential Recovery, Buffer Overflow, Secure Boot Bypass
- **Protocols** &mdash; TR-069/CWMP, HTTP/JSON-RPC, AT Commands, ADB
- **Secure Boot** &mdash; Boot chain analysis, signature verification, fuse/LCS bypass

## Tools & Skills

**Reverse Engineering:** IDA Pro 9.1 &bull; Ghidra 12 &bull; radare2  
**Languages:** Python &bull; C &bull; ARM Assembly (AArch64/ARM32)  
**Platforms:** Qualcomm (Balong/HiSi) &bull; MediaTek &bull; Unisoc (Orca) &bull; Fibocom  
**Infrastructure:** macOS &bull; Kali Linux &bull; Docker &bull; Custom SDR lab hardware

---

## Disclosure Policy

- 90-day coordinated disclosure on all findings
- Vendor notification before any public release
- All research on personally owned hardware only
- CERT/CC and CISA coordination for critical infrastructure devices
- Responsible disclosure &mdash; no weaponized PoCs published

---

## Contact

**Company:** TAHA Computers & Requisites Trading L.L.C  
**Email:** security@tahacomputers.ae  
**Website:** [tahacomputers.ae](https://tahacomputers.ae)  
**HackerOne:** [danish1162](https://hackerone.com/danish1162)  
**Bugcrowd:** [danish1162](https://bugcrowd.com/danish1162)
