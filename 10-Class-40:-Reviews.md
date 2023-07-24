# **Module 01: Governance, Risk, and Compliance (GRC)**

**This module concerns everything that is administration, processes, policies, procedures, etc...**

Topics addressed:

* CIA Triad

> Used to describe the three main goals of cybersecurity: confidentiality, integrity, and availability.

* Non-repudiation
* Frameworks

> Frameworks are a set of practices and processes that guide various things within cybersecurity. With regard to the administration and management of cyber we also have this type of framework processes (e.g. NIST framework - series of good practices and rules for managing a company's security structure -, ISO 27001 - concerns about cloud security -, SOC2 - set of more administrative practices that companies adopt depending on the line of business where they operate -, etc ...).

* Security Controls

> Security Controls are measures and countermeasures to mitigate risks within the organization. They are categorized based on their mechanism of action: the way that they achieve their objectives.

* Security Control Categories

> **Technical Controls** enforce confidentiality, integrity, and availability in the digital space. Examples of technical security controls include firewall rules, access controls lists, intrusion prevention systems, and encryption.

> **Operational Controls** include the processes that we put in place to manage technology in a secure manner. These includes user access reviews, log monitoring, and vulnerability management.

> **Managerial Controls** are procedural mechanisms that focus on the mechanics of the risk management process. Examples of administrative controls include periodic risk assessments, security planning exercises, and the incorporation of security into the organization's change management, service acquisition, and project management practices.

* Security Control Types 

> **Preventive Controls** indent to stop a security issue before it occurs. Firewalls and encryption are examples of preventive controls.

> **Detective Controls** identify security events that have already occured. Intrusion detection systems are detective controls.

> **Corrective Controls** remediate security issues that have already occured. Restoring backups after a ransomware attack is an example of a corrective control.

> **Deterrent Controls** seek to prevent an attacker from attempting to violate security policies. Vicious guard dogs and barbed wire fences are examples of deterrent controls.

> **Physical Controls** are security controls that impact the physical world. Examples of physical security controls include fences, perimeter lighting, locks, fire supression systems, and burglar alarms.

> **Compensating Controls** are controls designed to mitigate the risk assocaited with exceptions made to a security policy.

* Risk Analysis

Futhermore, it was addressed the most correct way to implement security controls. There are a number of practices to take before implementing security controls. Before implementing, it is important to do a risk analysis.

> Risk analysis is an analysis in order to inform the company of what priorities it has to have regarding the security posture. Risk is probability and impact. It is art of the idea that I have enough information at the administrative and management level to implement security controls.

* Systems Hardening

Hardening techniques focus on reducing the attack surface of an endpoint system by disabling unnecessary or unwanted services, configuring security options from defaults to more secure settings that match the device's risk profile and security need, and making other changes to secure the system.

# **Module 02: Data Security**

**This module talks about data security. Data does not exist in a single state (at rest, in transit and in processing). Naturally, if there are three different ways they exist, there will also be three different security controls. However, there is a principle common to the different states, which is the principle of encryption.**

* Data Loss Prevention (DLP)

> Strategy to prevent data loss in the system. Here comes the idea of data classification. Different classified data must have a difference loss concern.

* PKI

> Certificates guarantee the person's authenticity and integrity as well. CA issues certificates. CSR, or Certificate Signing Request, request for a CA to issue a certificate.

* PGP

> Encryption protocol for sending emails. PGP ensures confidentiality when sending emails


# **Module 03: Security Operations**

**This module talks about cybersecurity's everyday life.**

* Security Information and Event Management (SIEM)

> Category of software that is the central entity of any company (e.g. splunk, wazuh)

* Intrusion Prevention System (IPS)

> Piece of software that allow detection and prevention of an attack (e.g. snort)

* Intrusion Detection System (IDS)

> Piece of software that allow detection of an attack (e.g. Suricata)

# **Module 04: Cloud Security**

**This module talks about security in the cloud. More and more people are transferring services to the cloud. The concerns are the same, what differs are the tools.**

* Identity and Access Management (IAM)

> Management of access to services within a company.

# **Module 06: Threat Modeling and Analysis**

After having well-defined security operations, such as, SOC, SIEM, policies, large companies have this practice of trying to be one step ahead of threat actors. And for that, representation of threats to that specific company is necessary. This representation is what we call threat modeling. This concept aims to create a model of what will be a threat that is very likely to attack the organization through the emulation of tactics, techniques and procedures of threat actors that are part of a reference for these threat actors, MITRE ATT. t

Also, to create a threat actor model it is necessary to make use of this tool to map what are the tactics, techniques and procedures that are known by threat actors in the real world.

In addition, it is necessary to understand what is the position of my company in relation to these threats. To begin to understand this, they use a data flow diagram where you can see the data flows. It's very granular and very specific and differs from company to company. A data flow diagram allow us to create a model in order to tell us in a more granular way where and how (protocols and communication channels) the data travels.

# **Module 07: Threat Hunting**

Threat hunting is a proactive approach where we assume that the threat already exists in the system but it is not yet realized that they are there. We are not waiting for alerts or responding to incidents. Detection controls if robust and well configured they resolve and detect 90% of malicious activity before it enters the system. The other 10% is where threat hunting comes in. Threat hunting is the proactive search for signs of compromise that already exist in the system, better known as indicators of compromise (IoC). It is through this IoCs search that we realize if the system has been compromised.

* YARA rules

> Detect malware

* RITA and Zeek 

> Tools to do threat hunting activities

# **Module 08: Web Application Security**

** This module is entirely dedicated to protecting web applications.**

* OWASP Top 10 

> Document that serves as a basis for the most prevalent vulnerabilities in web applications. It is a good starting point. Through them it is possible to verify if these vulnerabilities actually exist or not and how to exploit them on the web. This exploration is done through a category of tools called web proxies that serve in various ways and forms such as ZAP (OWASP) and BurpSuite (PortSwigger).