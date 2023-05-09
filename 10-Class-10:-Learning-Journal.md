# **Introduction**
***

[Date: 2023/05/09]

In this Class 10: Learning Journal, I am going to talk about the main ideas/concepts covered in the incident response plan and advanced event logging  lecture.

After that, I am going to make a refletion based on the question referred at the end of this page.

# **Today I Learned**
***

## **Incident Response Plan**

### **Incident Response Process**

* Preparation: described procedures and tools that will be used in incident response
* Identification: identification of an incident; alerts; 
* Containment: before eradication it is essential to study the problem and put the infect machine(s) in a different network
* Eradication: eliminate the threat
* Recovery: certification that everything is back to normal
* Post-incident activity: understand what happened; understand the cause; 

> A business continuity plan (BCP) is a document that consists of the critical information an organization needs to continue operating during an unplanned event. The BCP states the essential functions of the business, identifies which systems and processes must be sustained, and details how to maintain them.

### **Cyber Incident Response Team**

Reporting, categorizing, and prioritizing (triage).

CIRT (Computer Incident Response Team).

CERT (Computer Emergency Response Team).

CSIRT (Computer Security Incident Response Team).

SOC (Security Operations Center).

Management/decision-making authority.

Incident analysts.

24/7 availability.

Roles beyond technical response:

* Legal
* Human Resources (HR)
* Marketing

### **Incident Identification**

Precursors and detection channels:

* Security mechanisms (IDS, log analysis, alerts)
* Manual inspections
* Notification procedures
* Public reporting
* Confidential reporting/whistleblowing

First responder:

* Member of CIRT taking charge of a reported incident

Analysis and incident identification:

* Classify and prioritize
* Downgrade low priority alerts to log-only

### **Security and Information Event Management (SIEM)**

Correlation:

* Static rules and logical expressions
* Threat intelligence feeds
* AU-assisted analysis

Retention:

* Preserve evidence of attack
* Facilitate threat hunting and restrospective incident identification

## **Advanced Event Logging**

Syslog:

* Logging format, protocol, and server (daemon) software
* PRI - facility (eg. kernel) and severity
* Timestamp
* Host
* Message part

Rsyslog and syslog-ng.

journalctl:

* Binary logging

Nxlog:

* Log normalization tool

### **About Syslog**

Syslog is a Message Logging Standard for data about status, events, diagnostics, etc.

Uses UDP ports 514 and 601.

Severity levels:

* Level 0 = Emergency
* Level 5 = Warning
* Level 6 = Informational
* Level 7 = Debugging

Syslog servers collect and archive syslog data.

### **Network, OS, and Security Log Files**

System and security logs:

* Application
* Security/audit
* System
* Setup
* Forwarded events

Network logs:

* Traffic and access data from network appliances

Authentication logs:

* Security log or RADIUS/TABACS+ application logs

Vulnerability scan output.

### **The Problem...**

Windows event logging isn't greatest for detecting security problems.

* Must correlate multiple different logs
* Example: What is the parent process?

### **The Solution...**

System Monitor (Sysmon) is an installable software from Microsoft Sysinternals that enhances event logging capabilities.

* Runs as a background service
* Gathers detailed information about process creations, netowrk connections, and changes to file creation time
* Widely used by security teams to improve log data quality on Windows endpoints

## **Reverse TCP Attack**

Reverse TCP (often called reverse shell) is an attack whereby the attacker is a TCP server issuing commands to the client.

* This is backwards from a normal shell which is a forward TCP connection
* In a normal shell, the client issues commands to the server


# **Reflection**
***

