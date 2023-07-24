# **Introduction**

# **Today I Learned**

## **Vulnerability Analyst**

A vulnerability analyst security professional that detects weaknesses in networks and then takes measures to help the organization correct and strengthen the system's security levels.

* Develops risk-based mitigation strategies for networks, operating systems, and applications
* Organize network-based to identify possible network security attacks and host-based scans to identify vulnerabilities in workstations, servers, and other network hosts
* Salary range: $75,000-92,600

A vulnerability is a weakness in an information system, system security procedures, internal controls, or implementation that could be exploited or triggered by a threat source.

* Important to differentiate vulnerability, exploit, and risk
* Not all vulnerabilities are likely to be exploited or high risk
* Prioritize your vulnerabilities

Common Weakness Enumeration (CWE) is a community-developed list of software and hardware weakness types. (MITRE)

## **Vulnerability Assessments**

Tenable's Nessus is a commercial vulnerability scanning software.

* Free for non-enterprise use
* Nessus Essentials allows you to scan an environment (up to 16 IP address perscanner) with the same high-speed, in-depth assessments and agentless scanning convenience that Nessus subscribers enjoy

## **Penetration Testing**

Why do organizations request penetration testing?

* Compliance
* Confidentiality, revenue, goodwill
* Verify secure configurations
* Security training
* Testing new technology

## **Outdated Terms**

An ethical hacker is someone who performs the legal exploitations of vulnerabilities for companies with their express permission.

* Not a professional job title
* Not a useful industry terminology

Wearing hats (outdated role designations).

* Black hat hackers circumvent computer defenses illegally
* White hat hackers are ethical professionals paid to circumvent computer defenses
* Gray hat hackers are on the fence


A penetration test is formalized hacking process where vulnerabilities are discovered and exploited.

* Simulate real-world attacks
* Findings are documented and reported

Security testing is not a penetration test. 

* Test software behavior for security problems
* Bring an outdated system up to date
* Software security testing during SDLC

Vulnerability testing is not a penetration test.

Pentest stages (Imperva version):

**Phase 1: Planning & Reconnaissance**

* Define scope (which apps, services, IP addresses, networks I can test?; RoE or, Rules of Engagement) and goals of test
* Gather intelligence on target

**Phase 2: Scanning**

* How will a target application respond: static analysis and dynamic analysis
* Enumeration

**Phase 3: Gaining Access**

* Social engineering
* Web app attacks

**Phase 4: Maintaining Access**

* Achieving persistence = APT

**Phase 5: Analysis**

* Compile results of testing into reports: Vulnerabilities discovered and exploited; Sensitive data/systems accessed

## **Phase 1: Plan & Recon**

### **Planning**

How will approach this pentest?
What does the client need from us? 
* Report deliverables: Offensive Security Pentest Report

### **Scope of work**

Rules of engagement dictate in clear, unambiguous terms the limits to the pentest engagement.

* Example: Allowed to access a system but not change it or damage it

Pentesters perform reconnaissance against their target in order to gain more information about what they're about to attack.

* Military lingo is "targeting"

Types of reconnaissance.

* Passive: OSINT, observing, and sniffing. Information Gathering

> **Open Source Intelligence (OSINT)** consists of publicly available information on the target

* Active: Interacting with the target and probing network for weaknesses

Desired intelligence and outcomes.

* Company background
* Document: Penetration testing plan
* Penetration test objectives and scope
* Objectives: List exactly what will be tested; Mutually agreed boundaries; Exclusions and constraints; Downtime and affected parties; Approach and documentation; Key findings; Business metrics and impact

## **Maltego**

How can we perform target investigation to learn more about a company and its web footprint?

"Maltego is an open source intelligence (OSINT) and graphical link analysis tool for gathering and connecting information for investigative tasks."

* Desktop client
* Supports data integration

A Maltego object/entity is either:

* A person, company, domain, IP address, etc
* An artifact of online activity

A Maltego transform helps the user discover relationships to existing entities.