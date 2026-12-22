
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,35:FF408D,70:8B5CF6,100:00B8FF&height=220&section=header&text=MF0486_3&fontSize=54&fontColor=FFFFFF&animation=fadeIn&fontAlignY=35&desc=Computer%20Systems%20Security&descAlignY=58&descSize=22" />

# 🛡️ MF0486_3 — Seguridad en equipos informáticos

**IFCT0109 — Information Security**

`Blue Team | System Hardening | Network Defence | IAM`

![Cybersecurity](https://img.shields.io/badge/CYBERSECURITY-0B1120?style=for-the-badge)
![Blue Team](https://img.shields.io/badge/BLUE_TEAM-00B8FF?style=for-the-badge)
![Hardening](https://img.shields.io/badge/HARDENING-8B5CF6?style=for-the-badge)
![Security](https://img.shields.io/badge/DEFENSIVE_SECURITY-FF408D?style=for-the-badge)

**Sandra De Tena Gómez**

[🏠 Main Portfolio](../../README.md) · [🎓 IFCT0109](../README.md)

</div>

---

## 📋 Module Overview

This module focuses on identifying security risks, protecting computer systems, implementing defensive security measures and validating security controls in Linux and Windows Server environments.

The documented laboratories demonstrate a practical approach to cybersecurity through infrastructure assessment, access management, system hardening, network protection and security monitoring.

| Information | Details |
| :---: | :---: |
| Professional programme | IFCT0109 — Seguridad Informática |
| Module | MF0486_3 |
| Module name | Seguridad en equipos informáticos |
| Professional level | Level 3 |
| Security orientation | Defensive Security & Blue Team |
| Environment | Virtualised cybersecurity laboratory |
| Status | 🟡 In progress |

---

## 🎯 Learning Objectives

- Identify vulnerabilities and unnecessary network exposure.
- Implement secure system configurations.
- Apply the principle of least privilege.
- Configure and manage identity and access controls.
- Protect Linux and Windows Server environments.
- Implement network traffic filtering policies.
- Analyse security events and firewall logs.
- Validate the effectiveness of defensive security controls.
- Document technical procedures and security evidence.

---

## 🧪 Cybersecurity Laboratories

| Activity | Laboratory | Main Security Domain | Status |
| :---: | :---: | :---: | :---: |
| A20 | [Active Directory](./A20-Active-Directory/) | Identity & Access Management | ✅ Documented |
| A23 | [Network Security](./A23-Network-Security/) | Network Security | ✅ Documented |
| A24 | [Server Hardening](./A24-Server-Hardening/) | System Hardening | ✅ Documented |
| A25 | [Firewall Hardening](./A25-Firewall-Hardening/) | Network Defence | ✅ Documented |
| A26 | Case Closure | Final Security Assessment | 🟡 Pending |

---

## 📂 Laboratory Details

### A20 — Active Directory

![IAM](https://img.shields.io/badge/IAM-0078D4?style=flat-square)
![Windows Server](https://img.shields.io/badge/WINDOWS_SERVER-0078D4?style=flat-square)
![Access Control](https://img.shields.io/badge/ACCESS_CONTROL-8B5CF6?style=flat-square)

Implementation and administration of a centralised identity management infrastructure using Active Directory.

**Technical areas:**

- Active Directory Domain Services.
- Domain administration.
- Organisational units.
- User and group management.
- Authentication and authorisation.
- Access control.

[📖 View laboratory documentation and evidence](./A20-Active-Directory/)

---

### A23 — Network Security

![Network Security](https://img.shields.io/badge/NETWORK_SECURITY-00B8FF?style=flat-square)
![Nmap](https://img.shields.io/badge/NMAP-4285F4?style=flat-square)
![Auditing](https://img.shields.io/badge/SECURITY_AUDITING-FF7139?style=flat-square)

Assessment of network connectivity, exposed services and security risks within an authorised virtual laboratory.

**Technical areas:**

- Network connectivity verification.
- Network discovery and enumeration.
- Port and service identification.
- Network exposure assessment.
- Security risk identification.

[📖 View laboratory documentation and evidence](./A23-Network-Security/)

---

### A24 — Server Hardening

![Linux](https://img.shields.io/badge/LINUX-FCC624?style=flat-square&logo=linux&logoColor=black)
![Windows Server](https://img.shields.io/badge/WINDOWS_SERVER-0078D4?style=flat-square)
![Hardening](https://img.shields.io/badge/HARDENING-8B5CF6?style=flat-square)

Implementation of defensive security measures to reduce the attack surface of Linux and Windows Server systems.

**Technical areas:**

- Security updates and package management.
- Removal of unnecessary services.
- Service configuration hardening.
- Microsoft Defender verification.
- Group Policy configuration.
- SMB and NTFS permissions.
- Security auditing.
- Access control validation.

**Documented evidence:** 43 screenshots.

[📖 View laboratory documentation and evidence](./A24-Server-Hardening/)

---

### A25 — Firewall Hardening

![UFW](https://img.shields.io/badge/UFW-E95420?style=flat-square)
![Windows Firewall](https://img.shields.io/badge/WINDOWS_FIREWALL-0078D4?style=flat-square)
![Logging](https://img.shields.io/badge/SECURITY_LOGGING-FF408D?style=flat-square)

Configuration, restriction and validation of firewall policies in Debian Linux and Windows Server.

**Technical areas:**

- UFW firewall configuration.
- Default deny inbound policy.
- IP-based SSH access restrictions.
- Windows Defender Firewall.
- WinRM and ADWS access restrictions.
- Firewall logging.
- Allowed and blocked connection testing.
- Final firewall security verification.

**Documented evidence:** 37 screenshots.

[📖 View laboratory documentation and evidence](./A25-Firewall-Hardening/)

---

## 🖥️ Laboratory Infrastructure

The laboratories use an isolated virtual network to simulate an enterprise infrastructure and safely validate security controls.

| Machine | Operating System | IP Address | Role |
| :---: | :---: | :---: | :---: |
| V1 | Kali Linux | 192.168.10.100 | Security Administration & Auditing |
| V2 | Debian Linux | 192.168.10.10 | Linux Server — srv-fisios |
| V3 | Windows Server | 192.168.10.20 | Domain Controller — dc-fisios |

### Network Topology

```mermaid
flowchart TD
    K["V1 — Kali Linux<br/>192.168.10.100<br/>Security Administration"]
    N["Internal Network<br/>int-lan<br/>192.168.10.0/24"]
    L["V2 — Debian Linux<br/>192.168.10.10<br/>srv-fisios"]
    W["V3 — Windows Server<br/>192.168.10.20<br/>dc-fisios"]
    D["Active Directory<br/>fisios.internal"]

    K --- N
    N --- L
    N --- W
    W --- D

    classDef kali fill:#0B1120,stroke:#00B8FF,color:#FFFFFF
    classDef network fill:#0B1120,stroke:#8B5CF6,color:#FFFFFF
    classDef linux fill:#0B1120,stroke:#FF7139,color:#FFFFFF
    classDef windows fill:#0B1120,stroke:#FF408D,color:#FFFFFF

    class K kali
    class N network
    class L linux
    class W,D windows
```

| Network Parameter | Configuration |
| :---: | :---: |
| Virtualisation | Oracle VirtualBox |
| Virtual network | int-lan |
| Network range | 192.168.10.0/24 |
| Active Directory domain | fisios.internal |
| Environment | Controlled virtual laboratory |

---

## 🔐 Security Controls Implemented

| Security Control | Technology | Related Activity |
| :---: | :---: | :---: |
| Identity management | Active Directory | A20 |
| Network enumeration | Nmap | A23 |
| Attack surface reduction | Linux & Windows Server | A24 |
| Endpoint protection | Microsoft Defender | A24 |
| Access permissions | NTFS & SMB | A24 |
| System security auditing | Windows Event Viewer | A24 |
| Linux firewall | UFW | A25 |
| Windows firewall | Windows Defender Firewall | A25 |
| Administrative port restrictions | IP-based filtering | A25 |
| Security event logging | Journalctl & Firewall Logs | A25 |

---

## ✅ Firewall Security Validation

The final A25 verification demonstrated that administrative access restrictions were enforced while selected essential services remained reachable.

| Source | Destination | Service | Port | Observed Result |
| :---: | :---: | :---: | :---: | :---: |
| Kali Linux | Debian | SSH | 22/TCP | ✅ Allowed |
| Windows Server | Debian | SSH | 22/TCP | 🔴 Blocked |
| Debian | Windows Server | WinRM | 5985/TCP | 🔴 Blocked |
| Debian | Windows Server | ADWS | 9389/TCP | 🔴 Blocked |
| Kali Linux | Windows Server | WinRM | 5985/TCP | ✅ Open |
| Kali Linux | Windows Server | ADWS | 9389/TCP | ✅ Open |
| Debian | Windows Server | LDAP | 389/TCP | ✅ Open |
| Debian | Windows Server | SMB | 445/TCP | ✅ Open |

Firewall logs confirmed dropped TCP connections from Debian to the restricted Windows Server administrative ports.

Open port results demonstrate network reachability, not successful authentication or full application-level functionality.

---

## 🛠️ Technologies and Tools

<div align="center">

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=for-the-badge)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4285F4?style=for-the-badge)
![Netcat](https://img.shields.io/badge/Netcat-0B1120?style=for-the-badge)
![UFW](https://img.shields.io/badge/UFW-E95420?style=for-the-badge)
![Windows Firewall](https://img.shields.io/badge/Windows_Firewall-0078D4?style=for-the-badge)
![Microsoft Defender](https://img.shields.io/badge/Microsoft_Defender-0078D4?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![SSH](https://img.shields.io/badge/SSH-4EAA25?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)

</div>

---

## 📚 Technical Documentation and Evidence

Each laboratory maintains independent technical documentation describing the implemented configurations, procedures, results and supporting evidence.

| Repository Resource | Description |
| :---: | :---: |
| README.md | Technical documentation |
| evidencias/ | Screenshots and practical evidence |
| Git commits | Version control and traceability |
| Pull Requests | Integration of documented activities |

### Portfolio Indicators

| Indicator | Result |
| :---: | :---: |
| Published laboratories | 4 |
| Virtual machines | 3 |
| Documented server environments | 2 |
| Evidence in A24 | 43 screenshots |
| Evidence in A25 | 37 screenshots |
| Combined evidence in A24 and A25 | 80 screenshots |

---

## 🧭 Security Methodology

The laboratories follow a structured defensive security methodology.

```mermaid
flowchart TD
    A["1. Infrastructure Assessment"]
    B["2. Risk Identification"]
    C["3. Security Configuration"]
    D["4. Hardening"]
    E["5. Security Validation"]
    F["6. Log Analysis"]
    G["7. Documentation and Evidence"]

    A --> B --> C --> D --> E --> F --> G

    classDef orange fill:#0B1120,stroke:#FF7139,color:#FFFFFF
    classDef pink fill:#0B1120,stroke:#FF408D,color:#FFFFFF
    classDef purple fill:#0B1120,stroke:#8B5CF6,color:#FFFFFF
    classDef blue fill:#0B1120,stroke:#00B8FF,color:#FFFFFF

    class A,B orange
    class C,D pink
    class E,F purple
    class G blue
```

---

## 🛡️ Professional Security Principles

- Defence in depth.
- Principle of least privilege.
- Attack surface reduction.
- Secure configuration.
- Access control.
- Security monitoring.
- Accountability and traceability.
- Evidence-based security validation.

---

## 📈 Module Progress

| Activity | Technical Documentation | Status |
| :---: | :---: | :---: |
| A20 | Available | ✅ Published |
| A23 | Available | ✅ Published |
| A24 | Available | ✅ Published |
| A25 | Available | ✅ Published |
| A26 | Pending | 🟡 Planned |

The module remains in progress.

Laboratory closure and final case documentation will be incorporated as the remaining activities are completed.

---

## ⚖️ Ethical and Legal Scope

All activities are performed within controlled and authorised virtual environments for educational purposes.

The objective is to develop defensive cybersecurity skills, protect information systems, reduce security risks and validate the effectiveness of implemented security controls.

---

## 👩‍💻 Author

<div align="center">

### Sandra De Tena Gómez

**Information Security · Cybersecurity · Secure Development**

`Blue Team | GRC | AppSec`

*From Development to Defense*

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SandraDeTena)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sandradetena/)

[🎓 Back to IFCT0109](../README.md) · [🏠 Main Portfolio](../../README.md)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,35:FF408D,70:8B5CF6,100:00B8FF&height=120&section=footer" />

</div>
