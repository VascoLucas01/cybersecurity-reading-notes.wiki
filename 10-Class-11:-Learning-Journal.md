# **Introduction**
***

[Date: 2023/05/11]

In this Class 11: Learning Journal, I am going to talk about the main ideas/concepts covered in the XXXXXXXXXXX lecture.

After that, I am going to make a refletion based on the question referred at the end of this page.

# **Today I Learned**
***

## **Incident Response Process**

Framework: NIST SP800-61: The Incident Response Lifecycle

* Preparation
* Detection & Analysis
* Containment, Eradication & Recovery
* Post-Incident Activities



## **Linux Data Streams**

Linux data streams utilize Standard Input/Output (STDIO) for program input and output:

* SDTIN (file handle 0) is standard input: typically from the keyboard; can be redirected from any file
* STDOUT (file handle 1) is standard output: sends the data stream to the display by default; redirectable to a file or to pipe it to another program
* STDERR (file handle 2) is standard error


## **SOC Tools**

It is the "brain" of an organization's security.

A Security Operations Center (SOC) is a central team that monitors security infrastructure across the organization

What does a SOC do?

* Report on efficacy of security controls
* Risk management
* Incident response
* Threat intelligence: collection of important details; most desirable OS, machines, software, etc by attackers

## **SOC concepts**

* A security incident is an event involving the breach of a system's security policy in order to affect its integrity or availability and/or the unauthorized access or attempted access to it
* Incident Response (IR) is the process by which an organization handles a data breach or cyberattack, including remediation
* Threat hunters, however, do not perform the full IR lifecycle and instead focus on identification and detection; Proactive when attempting to find an incident without already know it

Data collection can and should be automated. What levels of data collection automation are there?

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/fdb65914-0e5a-4d42-9f12-75e3ac5a891e)

* SQRRL automation maturity model attempts to assess a company's automation maturity

## **SOC Tools Categories**

Security automation:

* Security automation and orchestration (SOAR) solutions coordinate, execute and automate tasks, facilitator faster response to cybersecurity attacks. It helps SIEM to coordinate logs and use them to incident response
* Example SOAR products: Exabeam Incident Responder, Splunk Phantom

Robotic process automation (RPA) is software that reduces the number of repetitive tasks necessary to operate a computer by "robotically" imitating those actions. 

* Example use cases: Application inventory tracking; Data loss detection; threat exposure
* Example RPA product: CyberArk RPA

Alternatively, SOCs use custom-developed software and code that automate processes and perform analysis

Log aggregation:

* Security Information and Event Management (SIEM) is software that aggregates and analyzes activity from many different resources in your IT infrastructure
* Examples: Splunk; Elastic/ELK Stack (open source)
* Performs: Event and log collection; Layered centric views or heterogeneous; Normalization; Correlation; Adaptability (scalable); Reporting and alerting

## **SIEM Fundamentals**






# **Reflection**
***