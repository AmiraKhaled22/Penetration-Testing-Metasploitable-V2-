# Metasploitable 2: 
medium: https://medium.com/p/b42cc1968649?postPublishedType=initial 

A comprehensive penetration testing walkthrough of the Metasploitable 2 vulnerable machine, demonstrating multiple attack paths from initial reconnaissance to full root compromise in a controlled lab environment.

This project documents the complete methodology used to identify, analyze, exploit, and chain together vulnerabilities across network services, web applications, databases, file-sharing services, and legacy protocols. The walkthrough covers both manual exploitation techniques and automated approaches using industry-standard security tools.

## Topics Covered

* Network reconnaissance and service enumeration with Nmap
* Vulnerability analysis and verification
* Exploitation of known CVEs and misconfigurations
* Web application compromise
* Database exploitation
* SMB, NFS, and legacy protocol attacks
* Credential harvesting and password cracking
* Privilege escalation techniques
* Persistence mechanisms
* Lateral movement concepts
* Attack chain development and impact analysis
* Security lessons learned and remediation recommendations

## Tools Used 

* Nmap
* Metasploit Framework
* Hydra
* Netcat
* Gobuster
* smbclient
* msfvenom
* John the Ripper
* Wireshark

## Lab Environment

* Attacker Machine: Kali Linux
* Target Machine: Metasploitable 2
* Isolated host-only virtual network

## Disclaimer

This repository is intended strictly for educational purposes and authorized security training. All testing was performed against Metasploitable 2, an intentionally vulnerable virtual machine designed for learning penetration testing techniques. Do not attempt these techniques against systems without explicit authorization.
