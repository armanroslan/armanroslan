# 👋 Hello, I'm Muhammad Arman
<a href="https://www.linkedin.com/in/muhdarman/"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:armanrt2002@gmail.com"><img src="https://img.shields.io/badge/-Email-D14836?&style=for-the-badge&logo=gmail&logoColor=white" /></a>

I'm an IT Executive based in Petaling Jaya, Selangor, Malaysia. My work covers Active Directory administration, end-user technical support, IT asset management, SharePoint, and basic network troubleshooting. I have a strong interest in cybersecurity and I'm building my career toward it. I hold a degree in Computer Networks from UiTM Arau along with Cisco certifications. Feel free to contact me via LinkedIn or email if you have any questions about my projects or want to connect.

## 🎯 Objective
I'm moving from general IT into cybersecurity, aiming for a Tier 1 SOC or Cybersecurity analyst role. My networking background and hands-on admin experience give me a solid base for triaging alerts and investigating incidents.

## 🧠 Skills
Wazuh (SIEM), log analysis, detection rules, active response, Active Directory, networking (VLAN, DHCP, DNS)

## 🛠️ Tools

### SIEM and Security Lab
<div>
    <img src="https://img.shields.io/badge/-Wazuh-005571?&style=for-the-badge&logoColor=white" />
    <img src="https://img.shields.io/badge/-Kali_Linux-557C94?&style=for-the-badge&logo=kalilinux&logoColor=white" />
    <img src="https://img.shields.io/badge/-VirtualBox-183A61?&style=for-the-badge&logo=virtualbox&logoColor=white" />
    <img src="https://img.shields.io/badge/-Ubuntu-E95420?&style=for-the-badge&logo=ubuntu&logoColor=white" />
</div>

### Networking
<div>
    <img src="https://img.shields.io/badge/-Cisco_Packet_Tracer-049FD9?&style=for-the-badge&logo=cisco&logoColor=white" />
</div>

### Scripting
<div>
    <img src="https://img.shields.io/badge/-Python-3776AB?&style=for-the-badge&logo=python&logoColor=white" />
</div>

## 🎓 Certifications
<div>
    <img src="https://img.shields.io/badge/-Introduction_To_Networks-049FD9?&style=for-the-badge&logo=cisco&logoColor=white" />
    <img src="https://img.shields.io/badge/-Switching,_Routing,_and_Wireless_Essentials-049FD9?&style=for-the-badge&logo=cisco&logoColor=white" />
    <img src="https://img.shields.io/badge/-Enterprise_Networking,_Security,_and_Automation-049FD9?&style=for-the-badge&logo=cisco&logoColor=white" />
    <img src="https://img.shields.io/badge/-Cybersecurity_Essentials-049FD9?&style=for-the-badge&logo=cisco&logoColor=white" />
</div>

## 🚀 Projects

### Home SOC Lab (Wazuh)
Built a Wazuh SIEM lab on VirtualBox with an Ubuntu server, a Windows 10 endpoint, and an Ubuntu Linux endpoint, then used it to generate and investigate real telemetry.
- Deployed Wazuh with archives enabled and connected Windows and Linux agents with Sysmon
- Analysed Windows security events (logons, account creation/deletion, group changes) and Linux SSH activity
- Built a SOC dashboard covering failed logons, account changes, and SSH authentication failures
- Configured file integrity monitoring on both endpoints
- Wrote custom detection rules (guest account enabled, repeated SSH login failures)
- Set up active response to automatically block an attacking IP with firewall-drop
- Wrote up an investigation report of the simulated attack

[View the repo](https://github.com/armanroslan/home-siem-lab)
