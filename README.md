# Cybersecurity Home Lab

## Overview
This repository documents my hands-on cybersecurity, networking and Linux system administration practice. I built an isolated virtual lab to investigate technical problems, configure services, test security controls and develop practical troubleshooting skills.

The exercises are structured around realistic IT support and security scenarios, with an emphasis on understanding why configurations work, how issues occur and how to verify solutions.

## Lab Environment
- Host: Windows PC
- Virtualisation: Oracle VirtualBox
- Systems: Ubuntu Linux and Kali Linux
- Networking: Isolated 10.10.10.0/24 lab network
- Additional tools: Cisco Packet Tracer, Nmap, SSH, tcpdump and Linux command-line utilities

## Practical Work Completed

### Linux System Administration
- Configured users, groups and file permissions.
- Configured and tested SSH access.
- Implemented firewall rules using UFW.
- Practised server and service troubleshooting.

### Network Configuration and Security
- Configured DNS using BIND and DHCP address allocation.
- Tested network connectivity and service availability.
- Used Nmap to identify exposed services in an authorised lab environment.
- Investigated network traffic and connectivity issues.

### VLANs, Routing and Access Controls
- Built separate IT, HR and Finance VLANs in Cisco Packet Tracer.
- Configured inter-VLAN routing using router subinterfaces.
- Implemented access control lists (ACLs) to restrict communication between departments.
- Verified permitted and blocked traffic through connectivity tests.


## Documented Investigations

The following case studies document practical technical investigations, including the scenario, troubleshooting methodology, commands used, findings and lessons learned.

### Network Security & Troubleshooting

**[Ticket #001 — Network Connectivity and Service Exposure](network-investigations/001-connectivity-and-service-exposure.md)**

Investigated connectivity between Ubuntu and Kali Linux virtual machines, verified SSH access, performed Nmap service discovery and reviewed firewall configurations.

**Skills demonstrated:** TCP/IP, Linux, Nmap, SSH, UFW, network troubleshooting and security fundamentals.


### VLAN Segmentation & Network Security

**[Ticket #002 — VLAN Segmentation & Access Control](network-investigations/002-vlan-segmentation-acls.md)**

Designed a simulated company network using three departmental VLANs, inter-VLAN routing and extended ACLs.

Investigated and resolved connectivity issues involving an incorrect default gateway and missing VLAN trunk configuration.

**Skills demonstrated:** Cisco Packet Tracer, VLANs, routing, switching, ACLs, network troubleshooting and security controls.


### Security Monitoring & Automation

**[Project #003 — Splunk Security Monitoring & Automated Reporting](security-monitoring/003-splunk-security-automation.md)**

Developed a security reporting workflow using Splunk Cloud, HEC, SPL, Make.com and Google Docs.

Explored authentication-event analysis, automated reporting and SIEM integration.

**Skills demonstrated:** Splunk, SIEM fundamentals, log analysis, SPL, APIs and security automation.

---

*Additional investigations will be added as the lab progresses.*
  
## Security and Ethics
All security testing is conducted within isolated, personally controlled lab environments. Any example data used in this repository is for educational purposes.

## About Me
I have completed a Bachelor of Information Technology at the University of Technology Sydney, with a focus on cybersecurity and networking. I use practical projects and home labs to develop skills in network security, systems administration, troubleshooting and security engineering.
