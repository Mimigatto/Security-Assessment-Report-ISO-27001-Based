#  Information Security Assessment Report (ISO/IEC 27001 Aligned)

##  Overview
This project presents a cybersecurity assessment conducted following the principles of ISO/IEC 27001 and ISO 19011.

The objective of the assessment is to identify vulnerabilities, evaluate risks, and provide recommendations to improve the overall security posture of the analyzed environment.

##  Scope
- Local network (LAN / hotspot)
- Connected devices (~21 hosts)
- Router / gateway
- Network services (HTTP, DNS, HTTPS)

##  Methodology
The assessment was performed using a risk-based approach aligned with ISO standards:

- ISO/IEC 27001 (Information Security Management)
- ISO 19011 (Audit Guidelines)

Activities included:
- Asset identification
- Vulnerability assessment
- Traffic analysis
- Risk evaluation

##  Tools Used
- **Nmap** → Network scanning and service detection  
- **Wireshark** → Network traffic analysis  
- **OpenVAS** → Vulnerability scanning  

##  Key Findings

### 🔴 Critical
- SMB default credentials (CVSS 10.0)
- High risk of unauthorized access and lateral movement

### 🟠 High
- Open ports exposing services
- Increased attack surface

### 🟡 Medium
- Unencrypted HTTP traffic
- Lack of DNS encryption (no DoH/DoT)


##  Risk Assessment
The overall risk level has been evaluated as:

 **Medium-High**

due to the presence of critical vulnerabilities and exposed services.

##  Recommendations

### Technical
- Disable default credentials
- Close unnecessary ports
- Enforce HTTPS
- Implement firewall rules
  
## 💻 Commands Used

### Nmap Scan
Basic service and version detection:
nmap -sV 192.168.1.XXX
Advanced scan (stealth + OS detection):
nmap -sS -A 192.168.1.XXX
### Wireshark Analysis
Filters used during traffic analysis:
tcp.flags.syn == 1 && tcp.flags.ack == 0
dns
http
icmp
for OT/mudbus:
tcp.port == 502

### Organizational
- Define security policies
- Improve access management
- Provide user awareness training

##  Standards Applied
- ISO/IEC 27001
- ISO 19011

##  Author
**Monruethai Sueksakan**  
Cybersecurity / OT Security Analyst  

##  Purpose
This project demonstrates practical skills in:
- Cybersecurity assessment
- Vulnerability analysis
- ISO-based auditing approach

