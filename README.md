# oss-audit--24BCG10024-
**Course:** Open Source Software (OSS NGMC)  
**Student:** Samrat Surya  
**Registration Number:** 24BCG10024  
**University:** VIT Bhopal University  
**Chosen Software:** LibreOffice — Open Source Office Suite  
**License of Chosen Software:** MPL 2.0 / LGPLv3+  

---

## About This Project

This repository contains five shell scripts created as part of the **Open Source Audit** project. The project focuses on analyzing **LibreOffice**, a powerful open-source office suite developed by :contentReference[oaicite:0]{index=0}.

The goal of this project is to understand:
- Open source philosophy  
- Linux system interaction  
- Software auditing techniques  
- Practical shell scripting  

---

## Repository Contents

| File | Description |
|------|-------------|
| `01_system_identity.sh` | Script 1 — System Identity Report |
| `02_package_inspector.sh` | Script 2 — FOSS Package Inspector |
| `03_disk_auditor.sh` | Script 3 — Disk and Permission Auditor |
| `04_log_analyzer.sh` | Script 4 — Log File Analyzer |
| `05_manifesto.sh` | Script 5 — Open Source Manifesto Generator |
| `README.md` | Project documentation |

---

## Script Descriptions

### Script 1 — System Identity Report
Displays detailed system information such as:
- Kernel version  
- Current user  
- System uptime  
- Date and time  
- OS distribution  

Also includes license notes related to open-source systems.

**Concepts Used:**  
Variables, command substitution, echo formatting  

---

### Script 2 — FOSS Package Inspector
Checks whether **LibreOffice** is installed on the system and displays:
- Installation status  
- Version information  
- Open-source ecosystem note  

**Concepts Used:**  
if-else, case statement, dpkg, command detection  

---

### Script 3 — Disk and Permission Auditor
Analyzes important Linux directories and shows:
- Permissions  
- Ownership  
- Disk usage  
- Filesystem usage  

Also checks LibreOffice configuration directory.

**Concepts Used:**  
for loop, arrays, df, du, ls, awk  

---

### Script 4 — Log File Analyzer
Reads a log file and:
- Searches for a keyword (default: "error")  
- Counts matching lines  
- Displays last matching entries  

**Concepts Used:**  
while loop, grep, counters, arguments  

---

### Script 5 — Open Source Manifesto Generator
Generates a personalized open-source manifesto by:
- Taking user input  
- Creating a text file  
- Writing formatted content  

**Concepts Used:**  
read, file handling, date, string formatting  

---

## How to Run the Scripts

### Prerequisites
- Linux system (Ubuntu recommended)  
- Bash shell  
- LibreOffice installed  

Install LibreOffice:
```bash
sudo apt install libreoffice
