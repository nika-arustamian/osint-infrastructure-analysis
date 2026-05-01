# OSINT Infrastructure Analysis

## Project Overview
This project demonstrates an OSINT-based analysis of external IT infrastructure using publicly available tools.

The objective was to identify internet-facing assets, analyze technologies in use, and assess potential security risks.

---

## Tools Used
- Shodan
- DNS analysis
- OSINT techniques

---

## Findings

### Server 1
- IP: 195.50.7.35
- Role: Main web server (including regional subdomains such as brest, gomel, grodno, minsk, vitebsk)
- OS: Likely Linux (nginx)
- Open Ports: 80 (HTTP), 443 (HTTPS)
- Identified Risks:
  - Deprecated TLS versions (1.0, 1.1)
  - Use of AngularJS (deprecated)
  - Increased attack surface due to real-time technologies (socket.io)

---

### Server 2
- IP: 195.50.22.232
- Role: Server for additional services (CMS, search, storage-related services)
- OS: Likely Linux
- Open Ports: 80 (HTTP), 443 (HTTPS)
- Identified Risks:
  - Potential vulnerabilities in CMS and admin panels
  - Risk of unauthorized access

---

## Analysis

The infrastructure appears to be centralized, with multiple subdomains hosted on a single server.  
A separate server is used for specialized services, indicating role-based architecture.

The use of nginx suggests a standard web infrastructure, while the presence of outdated technologies introduces potential risks.

---

## Hypothesis

Based on the collected data, the organization likely uses a cloud-based infrastructure for hosting web services.

It is probable that internal systems (such as databases and administrative components) are isolated from the public network in accordance with network security principles.

---

## Screenshots

### Shodan IP Analysis
<img width="1662" height="785" alt="shodan-ip-analysis" src="https://github.com/user-attachments/assets/80353f52-7fa1-4ae3-a2d4-cf754573648d" />

### DNS Records
<img width="1638" height="862" alt="dns-records" src="https://github.com/user-attachments/assets/2989b919-7f71-45c3-88fe-717283ddd93f" />


### Infrastructure Table
<img width="1613" height="888" alt="infrastructure-table" src="https://github.com/user-attachments/assets/13d70c18-058b-40d1-bd5e-0a7304efcb9e" />

---

## What I Learned
- How to perform OSINT-based infrastructure analysis
- How to interpret Shodan data and DNS records
- How to identify potential risks in web technologies
- How to build logical hypotheses based on open-source intelligence
