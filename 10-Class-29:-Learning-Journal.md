# **Introduction**

[Date: 2023/06/23]

In this Class 23: Learning Journal, I am going to talk about the main ideas/concepts covered in the modeling a web application lecture.

# **Today I Learned**

## **T1070.001 Log Clearing**

ATT$CK details

* ID: T1070.001
* Sub-technique of: T1070
* Tactic: Defense Evasion
* PLatforms: Windows
* System requirements: Clearing the Windows event logs requires Administrator permissions
* Permissions Required: Administrator
* Data Sources: Command: Command Execution, Process: OS API Execution
* Defense Bypassed: Anti Virus, Host intrusion Prevention Systems, Log Analysis

## **Threat Modeling**

Threat modeling is the process of identifying and assessing the possible threat actors and attack vectors that pose a risk to the security of an app, network, or other system.

Why use threat modeling?

* Cyber education and awareness
* Create teachable moments for non-security teams to gain awareness
* Improve application security posture
* Fundamental to DevSecOps

### **SDLC**

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/3a3268d2-dd85-4929-9ecc-151269f4e497)

The Software Development Lifecycle (SDLC) is a systematic approach to developing software with great:

* Robustness
* Performance
* Security
* User experience (UX)

Software development security is one of the eight domains of the Certified Information Systems Security Professionals (CISSP) certification from ISC2

### *DevSecOps**

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/9ddeaf9d-131c-4679-8312-9c61dc2e599b)

Threat modeling helps build DevSecOps culture

* DevSecOps stands for development, security, and operations. It automates the integration of security at every phase of the SDLC.
* Development team and the operations team should: Share skill sets; Establish a common goal; Function as a unit.

### **Threat Modeling**

* **1. Design:** Capture all requirements for your system and create a data-flow diagram.
* **2. Break:** Apply a threat modeling framework to the data-flow diagram and find potential security issues.
* **3. Fix:** Decide how to approach each issue with the right combination of security controls.
* **4. Verify:** Verify requirements are met, issues are found, and secuirty controls are implemented.

Limitations of a network topology diagram:

* Nature of the traffic not defined
* Processes and interactions not defined
* Monoholic depiction of network hosts and not what the hosts do
* Threats not depicted
* Concepts such as user profiles not depicted

A **Data Flow Diagram (DFD)**, as the name indicates, shows the flow of data through the system:

* External entities
* Processes
* Data stores
* Data flows

Larger systems usually have composite processes, which expand into their own DFD.

Microsoft Threat Modeling Tool is a data flow diagram (DFD) design software that helps teams:

* Communicate about the security design of their systems
* Analyze those designs to potential security issues using a proven methodology
* Suggest and manage mitigations for security issues

## **STRIDE**

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/2320b13e-0199-4e66-b9b9-1489e51f0f7b)


As part of threat modeling, we should be able to understand and classify the many types of threats.

* Remember, we are threat modeling in order to proactively find and resolve security issues across our systems.

Refresher: What is a threat? (someone or something...)

* How is a threat different from a vulnerability, risk, or problem?
* A "model" is a representation of a threat

STRIDE is a threat modeling methodology for identifying and classifying threats to a system.

Acronym for

* Spoofing
* Tampering
* Repudiation
* Information Disclosure
* Denial of Service (DoS)
* Elevation of privilege

Security professionals use STRIDE to help answer the question "What can go wrong in this system?"

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/8e082d60-7309-419a-aabb-87a4eb76dc3f)

