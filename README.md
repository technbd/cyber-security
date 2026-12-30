## Cyber Security:

Cyber security is the practice of protecting computers, servers, networks, applications, and data from digital attacks. These attacks usually aim to steal data, disrupt services, extort money, or gain unauthorized access.


### Why Cyber Security Is Important:
- Protects personal data (passwords, banking info, identity)
- Prevents financial loss
- Ensures business continuity
- Protects national infrastructure (power, telecom, banking)
- Maintains trust in digital systems


### Main Areas of Cyber Security:

#### 1. Network Security:
- Firewalls
- IDS/IPS
- VPNs
- Zero Trust networking


#### 2. Application Security:
- Secure coding
- Web Application Firewall (WAF)
- Protection from SQL Injection, XSS, CSRF


#### 3. Information / Data Security:
- Encryption (AES, TLS)
- Access control
- Data Loss Prevention (DLP)


#### 4. Cloud Security (AWS, Azure, GCP):
- IAM policies
- Secure S3 buckets
- Cloud-native firewalls


#### 5. Endpoint Security
- Antivirus / EDR
- OS hardening
- Patch management







---
---


### Type of Attacks:



#### 1. Network attacks 
- Denial of Service (DoS)
- Distributed Denial of Service (DDoS)
- Man-in-the-Middle (MitM)
- ARP Spoofing
- DNS Spoofing
- IP Spoofing
- Packet Sniffing
- Session Hijacking
- DHCP Starvation
- VLAN Hopping
- TCP SYN Flood
- Rogue Access Point
- BGP Hijacking


#### 2. Operating System (OS) attacks
- Privilege Escalation
- Malware
- Ransomware
- Rootkit
- Trojan
- Backdoor
- Buffer Overflow
- Kernel Exploitation
- Password Brute Force
- Local Account Compromise
- Bootkit
- Unauthorized Remote Access


#### 3. Web application attacks
- **SQL Injection** (SQLi)
- **Cross-Site Scripting (XSS)**
- **Cross-Site Request Forgery (CSRF)**
- **Server-Side Request Forgery (SSRF)**
- **Insecure Direct Object Reference (IDOR)**
- **Remote Code Execution (RCE)**
- Local File Inclusion (LFI)
- Remote File Inclusion (RFI)
- Broken Access Control
- Authentication Bypass
- Command Injection
- Path Traversal
- Unrestricted File Upload
- Business Logic Abuse


#### 4. API attacks
- Broken Object Level Authorization (BOLA)
- Broken Function Level Authorization (BFLA)
- API Token Theft
- JWT Manipulation
- API Injection
- Excessive Data Exposure
- Resource Exhaustion
- API Credential Stuffing


#### 5. Database attacks
- SQL Injection
- NoSQL Injection
- Unauthorized Database Access
- Database Credential Theft
- Insider Threat
- Data Exfiltration
- Database Privilege Escalation
- Ransomware


#### 6. Cloud & container attacks
- Cloud Account Takeover
- Container Escape
- Container Image Tampering
- Cloud Metadata Abuse
- Cloud Storage Exposure
- Kubernetes API Abuse
- Cloud Credential Theft
- Supply Chain Attack


#### 7. User & identity-based attacks
- Phishing
- Spear Phishing
- Social Engineering
- Credential Stuffing
- Password Spraying
- MFA Fatigue
- SIM Swapping
- Identity Theft




### Meaning of Attack types:


| Attack type	| সাধারণ অর্থ | 
| ----------	| ---------- | 
| Phishing	| ভুয়া বার্তা বা ওয়েবসাইটের মাধ্যমে তথ্য হাতিয়ে নেওয়া | 
| Malware	| ক্ষতিকর সফটওয়্যারের মাধ্যমে সিস্টেমের ক্ষতি করা | 
| Ransomware	| ডেটা আটকে রেখে মুক্তিপণ দাবি করা | 
| DDoS	| অতিরিক্ত ট্রাফিক দিয়ে কোনো সেবা অচল করা | 
| Brute Force	| বারবার পাসওয়ার্ড অনুমান করে অ্যাকাউন্টে প্রবেশের চেষ্টা | 
| SQL Injection	| ডেটাবেস কুয়েরিতে অনাকাঙ্ক্ষিত নির্দেশনা ঢোকানো | 
| XSS	| ওয়েব পেজের মাধ্যমে ব্যবহারকারীর ব্রাউজারে ক্ষতিকর স্ক্রিপ্ট চালানো | 
| CSRF	| লগইন থাকা ব্যবহারকারীর অজান্তে কোনো কাজ করানো | 
| SSRF	| ওয়েব সার্ভারকে অনাকাঙ্ক্ষিত গন্তব্যে অনুরোধ পাঠাতে বাধ্য করা |
| IDOR	| অনুমতির ঘাটতির কারণে অন্য ব্যবহারকারীর রেকর্ডে প্রবেশ |
| Session Hijacking |	ব্যবহারকারীর সক্রিয় লগইন সেশন দখল করা | 
| Credential Stuffing	| আগে ফাঁস হওয়া লগইন তথ্য অন্য সেবায় ব্যবহার করা | 
| Man-in-the-Middle	| দুই পক্ষের যোগাযোগের মধ্যে অনধিকার প্রবেশ | 
| Supply Chain Attack	| সফটওয়্যারের কোনো নির্ভরশীল উপাদান বা সরবরাহকারীকে লক্ষ্য করা | 
| Insider Threat	| প্রতিষ্ঠানের ভেতরের অনুমোদিত অ্যাক্সেসের অপব্যবহার |




> Web App-এর সঙ্গে সরাসরি সম্পর্কিত কয়েকটি নাম হলো **SQL Injection**, **XSS**, **CSRF**, **IDOR**, **SSRF** এবং **Session Hijacking**।





### Security Testing Categories:

| Security testing category |	কী ধরনের ঝুঁকি নিয়ে কাজ করে |
| ------------------------- |	--------------------------- |
| Authentication	| ব্যবহারকারীর পরিচয় যাচাইয়ের দুর্বলতা |
| Authorization / Access Control	| অননুমোদিত তথ্য বা ফিচারে প্রবেশ | 
| Session Management	| লগইন সেশনের গোপনীয়তা ও মেয়াদ |
| SQL Injection	| ডেটাবেস কুয়েরিতে অনাকাঙ্ক্ষিত ইনপুটের ঝুঁকি |
| Cross-Site Scripting (XSS)	| ব্রাউজারে অনাকাঙ্ক্ষিত স্ক্রিপ্ট চলার ঝুঁকি |
| CSRF	| ব্যবহারকারীর অজান্তে অনাকাঙ্ক্ষিত কার্যক্রম |
| IDOR	| অন্য ব্যবহারকারীর রেকর্ডে অননুমোদিত প্রবেশ |
| SSRF	| সার্ভারকে অনাকাঙ্ক্ষিত গন্তব্যে অনুরোধ পাঠাতে বাধ্য করার ঝুঁকি | 
| File Upload	| ক্ষতিকর বা অননুমোদিত ফাইল |
| API Security	| API-এর মাধ্যমে ডেটা ও কার্যক্রমের অপব্যবহার |
| Rate Limiting	| অতিরিক্ত অনুরোধ ও স্বয়ংক্রিয় অপব্যবহার |
| SSL/TLS	| এনক্রিপ্টেড যোগাযোগের দুর্বলতা |
| Security Headers	| ব্রাউজারভিত্তিক সুরক্ষার ঘাটতি | 
| Server Configuration	| সার্ভারের ভুল কনফিগারেশন |
| Dependency Security	| থার্ড-পার্টি লাইব্রেরির দুর্বলতা |
| Database Security	| ডেটার গোপনীয়তা ও অখণ্ডতা | 
| Secrets Management	| পাসওয়ার্ড, টোকেন ও API key ফাঁস | 
| Business Logic	| অ্যাপের কার্যপ্রবাহের অপব্যবহার |
| Logging & Monitoring	| সন্দেহজনক কার্যক্রম শনাক্ত করার সক্ষমতা |
| Backup & Recovery	| ডেটা হারানো ও পুনরুদ্ধারের ঝুঁকি |






---
---



### Popular Cyber Security Tools:
- **Firewall**: iptables, pfSense
- **Intrusion Detection**: Snort, Suricata
- **SIEM**: Wazuh, Splunk
- **CrowdSec**: Community-driven attack prevention
- **Nmap**: Network scanning
- **Metasploit**: Penetration testing



### Cyber Security Best Practices:
- Use strong, unique passwords
- Enable MFA
- Keep systems updated
- Regular backups
- Use firewalls & antivirus
- Educate users (security awareness)
- Monitor logs and alerts




> **Cyber security means protecting your digital life from hackers and online threats.**







