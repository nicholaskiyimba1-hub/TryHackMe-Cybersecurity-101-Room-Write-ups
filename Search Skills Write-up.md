# Search Skills

## Overview

The **Search Skills** room introduces one of the most important abilities in cybersecurity: knowing **how to find accurate technical information efficiently**.

Cybersecurity professionals constantly research vulnerabilities, malware, operating systems, software documentation, and attack techniques. Rather than memorizing everything, they develop strong research skills using trusted search engines, security platforms, technical documentation, and open-source resources.

This room covered how to use specialized cybersecurity search tools, vulnerability databases, Linux documentation, and GitHub to solve technical problems more efficiently.

---

# Learning Objectives

After completing this room, I was able to:

Understand why research is a core cybersecurity skill.; Use Google effectively for technical searches.; Search internet-facing assets using Shodan.; Analyze files, URLs, and hashes with VirusTotal.; Research vulnerabilities using CVE databases.; Read Linux documentation using the `man` command.; Use GitHub as a learning and research platform.; Locate trusted technical documentation.; Develop a structured approach to solving technical problems.

---

# Topics Covered

## 1. Introduction

Cybersecurity professionals constantly encounter unfamiliar technologies and new security threats.

Instead of relying solely on memory, professionals know **where** and **how** to search for accurate information.

Good research skills improve:

Incident response; Penetration testing; Threat hunting; Malware analysis; Vulnerability management; System administration.

---

## 2. Google Search Techniques

Google remains one of the most powerful research tools when used correctly.

Examples include searching for:

Error messages; Command syntax; CVE identifiers; Software documentation; Network protocols.

Good searches use:

Exact keywords; Quotation marks; File types; Vendor names; Operating system versions.

---

## 3. Shodan

### What is Shodan?

Shodan is a search engine for internet-connected devices.

Unlike Google, which indexes websites, Shodan indexes:

Servers; Routers; Webcams; Industrial control systems; IoT devices; Firewalls; Public services.

### Why It Matters

Security professionals may use Shodan to discover exposed assets, audit infrastructure they are authorized to assess, identify publicly reachable services, and understand an organization's external attack surface. Finding a device in Shodan does not itself authorize testing or interaction with that device.

---

## 4. VirusTotal

### What is VirusTotal?

VirusTotal is an online service that analyzes submitted files, URLs, domains, and IP addresses using multiple antivirus engines and other threat-intelligence sources. A file hash can also be searched to check whether VirusTotal already has information about that sample. Uploading a file may share it with VirusTotal and its security partners or community, depending on the service and settings, so confidential, personal, or proprietary files should not be submitted without authorization. Searching a hash first can sometimes provide useful information without uploading the file itself.

### Why It Matters

VirusTotal helps analysts:

Investigate suspicious files; Check URL reputation; Validate Indicators of Compromise (IOCs); Research malware; Support incident response.

---

## 5. Vulnerability Databases (CVE)

### What is CVE?

Common Vulnerabilities and Exposures (CVE) is a standardized catalog of publicly disclosed security vulnerabilities.

Each vulnerability receives a unique identifier.

Example:

```text
CVE-2024-3094
```

### Why It Matters

CVE databases help professionals:

Research vulnerabilities; Understand affected software; Prioritize patching; Study exploit details; Improve vulnerability management.

---

## 6. Technical Documentation (man Pages)

Linux systems provide built-in documentation using the `man` command.

Examples:

```bash
man ls
```

```bash
man grep
```

Manual pages explain:

Command syntax; Available options; Examples; Usage.

Reading official documentation is one of the fastest ways to solve Linux problems.

---

## 7. GitHub

GitHub is much more than a code hosting platform.

It is one of the largest cybersecurity knowledge bases available.

Professionals use GitHub to:

Publish security tools; Share writeups; Learn scripting; Study open-source projects; Discover proof-of-concept exploits; Build professional portfolios.

Maintaining an active GitHub profile demonstrates technical growth and continuous learning.

---

# Practical Skills Gained

During this room, I learned how to:

Research technical problems efficiently.; Use Google for cybersecurity research.; Search internet-connected assets using Shodan.; Analyze suspicious files with VirusTotal.; Research vulnerabilities using CVE databases.; Navigate Linux documentation using `man`.; Locate official vendor documentation.; Explore cybersecurity projects on GitHub.; Identify trusted technical resources.; Apply OSINT principles during technical investigations.

---

# Tools Introduced

Google Search; Shodan; VirusTotal; CVE Database; Linux `man` pages; GitHub; Official technical documentation.

---

# Key Takeaways

One of the biggest lessons from this room is that cybersecurity professionals are not expected to memorize everything.

Instead, they become experts at:

Finding reliable information quickly; Verifying technical sources; Using specialized security platforms; Reading official documentation; Applying research to solve real-world security problems.

Strong research skills significantly improve efficiency in every cybersecurity role.

---

# Personal Reflection

This room completely changed how I think about learning cybersecurity.

I realized that becoming a good security professional is not about memorizing every command or vulnerability, it's about knowing where to find accurate information quickly.

Learning platforms like Shodan, VirusTotal, CVE databases, Linux manual pages, and GitHub showed me the importance of using trusted resources to investigate problems and continue learning independently.

These research skills will support every future area of cybersecurity that I study, from penetration testing to blue teaming and incident response.

---

# Room Information

**Category:** Platform; **Information:** TryHackMe.
**Category:** Room; **Information:** Search Skills.
**Category:** Difficulty; **Information:** Beginner.
**Category:** Learning Path; **Information:** Pre Security.
**Category:** Focus; **Information:** Cybersecurity Research & Technical Documentation.

---

# Author

**Nicholas Kiyimba**

Cybersecurity Student | Digital Forensics Student | TryHackMe Learner

> *"In cybersecurity, knowing where to find the answer is just as valuable as knowing the answer itself."*
