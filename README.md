# 🌐 External Penetration Testing Tools

External penetration testing simulates an **attacker on the internet** trying to breach public-facing assets like web apps, firewalls, DNS, mail servers, and VPNs.  
The workflow generally follows: **Recon → Scanning → Exploitation → Reporting**.

---

## 🔎 Reconnaissance & Information Gathering
- [**Nmap**](https://nmap.org/) – Port scanning, service detection, OS fingerprinting  
- [**Amass**](https://github.com/owasp-amass/amass) – Subdomain enumeration, DNS mapping  
- [**theHarvester**](https://github.com/laramies/theHarvester) – Collect emails, domains, employee names  
- [**Shodan**](https://www.shodan.io/) – Search engine for exposed devices & services  
- [**Recon-ng**](https://github.com/lanmaster53/recon-ng) – OSINT automation framework  

---

## 💻 Vulnerability Scanning
- [**OpenVAS / Greenbone**](https://www.openvas.org/) – Open-source vulnerability scanner  
- [**Nessus**](https://www.tenable.com/products/nessus) – Industry-standard vulnerability scanner (commercial)  
- [**Nikto**](https://cirt.net/Nikto2) – Web server misconfiguration & outdated software scanner  
- [**Qualys**](https://www.qualys.com/) – Cloud-based vulnerability management  

---

## 🌐 Web Application Testing
- [**OWASP ZAP**](https://www.zaproxy.org/) – Open-source web app scanner  
- [**Burp Suite (Community/Pro)**](https://portswigger.net/burp) – Intercepting proxy for web pentests  
- [**SQLmap**](http://sqlmap.org/) – Automated SQL injection & DB takeover  
- [**Wfuzz**](https://github.com/xmendez/wfuzz) – Web app brute-forcing (parameters, files, dirs)  
- [**Dirb / Gobuster**](https://github.com/OJ/gobuster) – Directory & file brute-force discovery  

---

## 🔐 Exploitation
- [**Metasploit Framework**](https://www.metasploit.com/) – Exploitation & post-exploitation framework  
- [**Exploit-DB**](https://www.exploit-db.com/) – Public database of known CVEs & exploits  
- [**Hydra**](https://github.com/vanhauser-thc/thc-hydra) – Fast brute-force tool for passwords & services  
- [**Medusa**](https://github.com/jmk-foofus/medusa) – Parallelized login brute-forcer  

---

## 📊 Reporting & Collaboration
- [**Dradis**](https://dradisframework.com/) – Collaboration & reporting tool for pentesters  
- [**Faraday**](https://www.faradaysec.com/) – Multi-user penetration testing reporting platform  

---

✅ **Summary**  
External Penetration Testing relies on:  
- **Recon:** *Nmap, Amass, Shodan*  
- **Scanning:** *OpenVAS, Nessus, Nikto*  
- **Exploitation:** *Metasploit, SQLmap, Hydra*  
- **Reporting:** *Dradis, Faraday*  

---
