# **Introduction**
***

[Date: 2023/04/28]

In this Class 08: Learning Journal, I am going to talk about the main ideas/concepts covered in the data loss prevention and data classification lecture.

# **Today I Learned**
***

It was a continuation of the previous lecture.

## **Rootkits**

Rootkits are malware that is specifically designed to allow attackers to access a system through a backdoor. Many modern rootkits also include capabilities that work to conceal the rootkit from detection through any of the variety of techniques, ranging from leveraging filesystem drivers to ensure that users cannot see the rootkit files, to infecting startup code in the master boot record (MBR) of a disk, thus allowing attacks against full-disk encryption systems.

Rootkit detection can be challenging, because a system infected with malware like this cannot be trusted. That means that the best way to detect rootkit is to test the suspected system from a trusted system or device. In cases where that isn't possible, rootkit detection tools look for behaviors and signatures that are typical of rootkits. Techniques like integrity checking and data validation against expected responses can also be useful for rootkit detection, and anti-rootkit tools often use a combination of these techniques to detect complex rootkits.

Once a rootkit is discovered, removal can be challenging. Although some antimalware and anti-rootkit tools are able to remove specific rootkits, the most common recommendation whenever possible is to rebuild the system or to restore it from a known good backup. As virtual machines, containers, system imaging, and software-defined environments have become more common, they have simplified restoration processes, and in many cases may be fast, or faster, than ensuring that a system infected with a rootkit has been properly and fully claned.

## **Harware Root of Trust**

* Hardware root of trust/trust anchor
* Attestation
* Trusted Platform Module (TPM)

### **Trusted Platform Module (TPM)**

* Hardware-based storage of cryptographic data
* Endorsement key
* Subkeys used in key storage, signature, and encryption operations
* Ownership secured via password

## **Boot Integrity**

* Unified extensible firmware interface (UEFI)
* Secure boot that validate digital signatures before running boot loader or OS kernel
* Measured boot use TPM to measure hashes of boot files at each stage
* Attestation report boot metrics and signatures to remote server

## **USB and Flash Drive Security**

* BadUSB

Exposes potential of malicious firmware; Malicious USB cable; Malicious flash drive

* Sheep dip

Sandbox system for testing new/suspect devices; Isolated from production network/data

## **Third-party Risk Management**

Supply chain and vendors:

* End-to-end process of supplying, manufacturing, distributing, and finally releasing goods and services to a customer
* Could malicious actors within supply chain introduce backdoor access via hardware/firmware components?
* Most companies must depend on governments/security services to ensure trustworthiness of market suppliers
* Consider implications of using second-hand equipment

## **Organizational Security Agreements**

* Memorandum of understanding (MOU) -> Intent to work together
* Business partnership agreement (BPA) -> Establish a formal partner relationship
* Non-disclosure agreement (NDA) -> Govern use and storage of shared confidential and private information
* Service level agreement (SLA) -> Establish metrics for service delivery and performance
* Measurement systems analysis (MSA) -> Evaluate data collection and statistical methods used for quality management

## **End of Life Systems and Lack of Vendor Support**

* Support lifecycles
* End of Life (EOL)
* End of Service Life (EOSL)
* Lack of vendor support

## **Data Classification**

* Public (unclassified): No confidentiality, but integrity and availability are important
* Confidential (secret): Subject to administrative and/or technical access controls
* Critical (top-secret)
* Proprietary: Owned information of commercial value
* Private/personal data: Data that can identify an individual
* Sensitive: Special categories of persronal data, such as beliefs, ethnic origin, or sexual orientation

### **Data Types**

* Personally identifiable information (PII)
* Customer data
* Health information
* Financial information
* Government data

### **Privacy Notices and Data Retention**

* Legislation and regulations: GDPR and rights of data subjects
* Privacy notices: Purpose of collecting personal information; consent to declared uses and storage
* Impact assessments: Assess and mitigate risks from collecting personal data
* Data retention: Keeping data securely to comply with policy/regulation/legislation; audit requirements versus privacy requirements

### **Security**

Confidentiality, integrity, and availability (CIA) attributes

### **Privacy**

Personal data about data subjects; Compliance with regulations; Rights of data subjects

### **Information life cycle management**

Creation/collection (classification); Distribution/use; Retention; Disposal

## **Data Roles and Responsibilities**

Oversight and management of a range of information assets within the organization.

* Data owner
* Data steward
* Data custodian
* Data privacy officer (DPO)
* Organizational roles in privacy legislation

## **Data Loss Prevention (DLP)**

### **Why DLP?**

Key drivers of DLP adoption:

* Growth of CISO role
* Compliance
* Complexity of technologies/mobile devices
* Data breaches
* Stolen data sold on dark web

### **Data Exfiltration**

Data exfiltration methods:

* Removable media
* Transferring over the network
* Communicating data over the network
* Taking a picture or video of text data 

Ordinary countermeasures:

* Ensure that all sensitive data is encrypted at rest
* Create and maintain offsite backups of data
* Ensure that systems storing or transmitting sensitive data are implementing access controls 
* Restrict the types of network channels that attackers can use
* Train users about document confidentiality and the use of encryption to store and transmit data securely

DLP products scan files for matched strings and prevent unauthorized copying or transfer:

* Policy server
* Endpoint agents
* Network agents

Cloud-based DLP

Remediation:

* Alert only
* Block
* Quarantine
* Tombstone

### **Detection Scenarios**

* True positive occurs when an actual threat is detected
* False positive occurs when a non-real threat is detected
* True negative occurs when no threat was present, and no threat was detected
* False negative occurs when an actual threat was present, but no threat was detected (most dangerous scenario)

![imagem](https://user-images.githubusercontent.com/110473841/235781227-bb166bca-79ca-444c-8489-e2afc844ded0.png)

### **DLP Concepts**

* Detection: Positive match - Data scanned meets policy
* Data Type: What data classification is associated (and therefore, compliance)
* Pattern: Text patterns the DLP system is looking for
* Policy
* Confidence level: How confident is the pattern detection is a true positive
