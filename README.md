## 🛡️ About Me:

I build networks, lock them down, then try to break in to prove the defences hold.
Cybersecurity student focused on **network security, defensive engineering and security automation**.

🎓 **Honours Bachelor of Information Technology (Cybersecurity)** · Seneca Polytechnic · graduating September 2028

🔭 Currently building: secure remote access (OpenVPN, jump host, PKI) for my [enterprise network project](https://github.com/nishit-parikh/secure-enterprise-network)

🌱 Interested in: blue-team operations, network defence, identity and access management, Agentic AI

## 🌐 Socials:


[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nishit-parikh-13b10833b/)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:parikhnishit2036@gmail.com)

## 🔐 Security Toolkit:

**Offensive & testing**

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-0E83CD?style=for-the-badge&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white)
![OWASP ZAP](https://img.shields.io/badge/OWASP%20ZAP-000000?style=for-the-badge&logo=owasp&logoColor=white)
![sqlmap](https://img.shields.io/badge/sqlmap-8B0000?style=for-the-badge&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Nessus](https://img.shields.io/badge/Nessus-00C176?style=for-the-badge&logoColor=white)

**Defensive & detection**

![Suricata](https://img.shields.io/badge/Suricata%20IPS-EF3B2D?style=for-the-badge&logoColor=white)
![ModSecurity](https://img.shields.io/badge/ModSecurity%20WAF-1F4E79?style=for-the-badge&logoColor=white)
![OWASP CRS](https://img.shields.io/badge/OWASP%20CRS-000000?style=for-the-badge&logo=owasp&logoColor=white)
![nftables](https://img.shields.io/badge/nftables-4B4B4B?style=for-the-badge&logo=linux&logoColor=white)
![OpenVPN](https://img.shields.io/badge/OpenVPN-EA7E20?style=for-the-badge&logo=openvpn&logoColor=white)
![PKI](https://img.shields.io/badge/PKI%20%2F%20TLS-2E7D32?style=for-the-badge&logo=letsencrypt&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![Logstash](https://img.shields.io/badge/Logstash-005571?style=for-the-badge&logo=logstash&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-005571?style=for-the-badge&logo=kibana&logoColor=white)

**Networking**

![OSPF](https://img.shields.io/badge/OSPF%20(FRR)-2F4F4F?style=for-the-badge&logoColor=white)
![VLAN](https://img.shields.io/badge/802.1Q%20VLANs-0F6AB4?style=for-the-badge&logoColor=white)
![Open vSwitch](https://img.shields.io/badge/Open%20vSwitch-5C6BC0?style=for-the-badge&logoColor=white)
![DNS](https://img.shields.io/badge/BIND9%20DNS-6A1B9A?style=for-the-badge&logoColor=white)
![DHCP](https://img.shields.io/badge/ISC%20DHCP-00897B?style=for-the-badge&logoColor=white)

**Systems, identity & automation**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white)

**Scripting**

![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)


## 🏗️ Featured Project:

### [secure-enterprise-network](https://github.com/nishit-parikh/secure-enterprise-network)

A multi-zone enterprise network built from scratch and hardened one layer at a time, with
real configs, network diagrams and test evidence for every stage.

| Stage | What I built | Stack |
|---|---|---|
| [01 · Segmented core network](https://github.com/nishit-parikh/secure-enterprise-network/tree/main/01-segmented-core-network) | 4 zones as 802.1Q VLANs, authenticated OSPF, default-deny router firewalls, split-horizon DNS, Active Directory | Open vSwitch · FRR · nftables · BIND9 |
| [02 · Host firewall automation](https://github.com/nishit-parikh/secure-enterprise-network/tree/main/02-host-firewall-automation) | A least-privilege firewall on every server, generated as code | Ansible · Jinja2 · WinRM |
| [03 · DMZ threat inspection](https://github.com/nishit-parikh/secure-enterprise-network/tree/main/03-dmz-threat-inspection) | Inline IPS and WAF with custom rules, proven against real attacks | Suricata · ModSecurity · OWASP CRS |
| [04 · Secure remote access](https://github.com/nishit-parikh/secure-enterprise-network/tree/main/04-secure-remote-access) | Certificate VPN, jump host, role-based access, private CA, HTTPS | OpenVPN · Easy-RSA · OpenSSH |
