# **Introduction**
***

[Date: 2023/05/11]

In this Class 11: Learning Journal, I am going to talk about the main ideas/concepts covered in the foundational SIEM ops lecture.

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

### **Splunk Concepts**

"Splunk Enterprise is a (SIEM) software product that enables you to search, analyze, and visualize the data gathered from the components of your IT infrastructure or business."

"Search Processing Language (SPL) is [the query language] designed by Splunk for use with Splunk software

SPL encompassess all the search commands and their functions, arguments, and clauses

* Syntax originally based on the Unix pipeline and SQL
* SPL scope: data searching; filtering; modification; manipulation; insertion; deletion"

Stages of the SIEM data pipeline in Splunk:

* Stage 1: Data input -> Data accessed from the source and turned into 64k blocks
* Stage 2: Data storage -> In the parsing place, the Splunk software examines, analyzes, and transforms the data; In the idexing phase, the Splunk software write parsed events to the idex queue. The main benefit of using this is to make sure the data is easily available for anyone at the time of the search; Individual indexes are created as objects in Splunk, and you define what scope of data gets monitored and goes into each index.
* Stage 3: Data searching -> How data is accessed, used, and viewed is controlled

### **Splunk Architecture**

An index is a repository for data. Indexes reside in flat files on the indexer, which transforms raw data into searchable events.

"In a distributed search environment, a [search head is a] Splunk Enterprise instance that handles search management functions, directing search requests to a set of search peers and then merging the results back to the user." 

"Forwarders provide reliable, secure data collection from various sources and deliver the data to Splunk Enterprise or Splunk Cloud for indexing and analysis.

Universal forwarders:

* Forward data from remote systems securely in real time
* Have minimal resource overhead and impact on endpoint performance
* Support thousands of machine data formats"


What data sources does Splunk support?

* Many! Includes old-fashioned syslog

What data sources will Splunk typically be setup with?

* Enterprise with multiple Windows Servers will forward their logs to Splunk

What ingestion techniques does Splunk support?

* Syslog via Sysmon
* Splunk Universal Data Forwarder

What are some common challenges/problems encountered with ingesting logs from many sources?

* Inconsistent time/date formatting
* Syntax issues






# **Reflection**
***