# **Introduction**
***

Before dive deep into systems hardening with CIS Standard I am going to talk about some concepts that are referred in [Class 01: Read Strategic Policy Development](https://github.com/VascoLucas01/cybersecurity-reading-notes/wiki/Class-01:-Read-Strategic-Policy-Development) and [Class 02: Learning Journal](https://github.com/VascoLucas01/cybersecurity-reading-notes/wiki/Class-02:-Learning-Journal) due to the fact that I want to highlight and explained those concepts again in a better manner.

So, let's talk about Frameworks.

# **Adopting Standard Frameworks**
***

Developing a cybersecurity program from scratch is a formidable undertaking. Organizations will have a wide variety of control objectives and tools at their disposal to meet those objectives. Teams facing tasks of developing a new security program or evaluating an existing program may find it challenging to cover a large amount of ground without a roadmap. Fortunately, several standard security frameworks are available to assist with this task and provide a standardized approach to developing cybersecurity programs.

## **NIST Cybersecurity Framework**

The National Institute of Standards and Technology (NIST) is responsible for developing cybersecurity standards across the U.S. federal government. The guidance and standard documents they produce in this process often have a wide applicability across the private sector and are commonly referred to by nongovernmental security analysts due to the fact that they are available in the public domain and are typically of very high quality.

In 2018, NIST released version 1.1 of Cybersecurity Framework (CSF) designed to assist organizations attempting to meet one or more of the following five objectives:

* Describe their current cybersecurity posture
* Describe their target state for cybersecurity
* Identify and prioritize oportunities for improvement within the context of a continuous and repeatable process
* Assess progress toward the target state
* Communicate among internal and external stakeholders about cybersecurity risks

![imagem](https://user-images.githubusercontent.com/110473841/231903393-dcc1fbc6-fcca-4dee-aa0d-5fe791efe575.png)

The NIST framework includes three components:

* **The Framework Core.** It is a set of five security functions that apply across all industries and sectors: identify, protect, detect, respond and recovery. The framework then divides these function into categories, subcategories, and information references.
* **The Framework Implementation.** It assess how an organization is positioned to meet cybersecurity objective.
* **The Framework Profiles.** It describes how a specific organization might approach the security functions covered by the Framework Core. An organization might use a framework profile to describe its current state and then a separate profile to describe its desired future state.

The NIST Cybersecurity Framework provides organizations with a sound approach to developing and evaluating the state of their cybersecurity programs.

## **NIST Risk Management Framework**

In addition to de CSF, NIST publishes a Risk Management Framework (RMF). The RMF is a mandatory standard for federal agencies that provides a formalized process that federal agencies msut follow to select, implement, and assess risk.based security and privacy controls. 

> **NOTE:** The RFM is a formal process for implementing security controls and authorizing system use, whereas the CSF provides a broad structure of cybersecurity controls.

## **ISO Standards**

The International Organization for Standardization (ISO) publishes a series of standards tha toffer best practices for cybersecurity and privacy. It is important to be familiar with four specific ISO standards:

* ISO 27001
* ISO 27002
* ISO 27701
* ISO 31000 

ISO 27001 is a standard document titled "Information technology - Security techniques - Information security management systems - Requirements.". This standard includes control objectives covering 14 categories:

* Information security policies
* Organization of information security
* Human resource activity
* Asset maangement
* Access control
* Cryptography
* Physical and environmental security
* Operations security
* Communications security
* System acquisition, development, and maintainance
* Supplier relationships
* Information security incident management
* Information security aspects of business continuity management
* Compliance with internal requirements, such as policies, and with external requirements, such as laws

The ISO 27001 standard was once the most commonly used information secuirty standard, but it is declining in popularity outside of highly regulated industries that require ISO compliance. Organizations in those industries may choose to formally adopt ISO 27001 and pursue certification programs, where an external assessor validates their complaince with the standard and certifies them as operating in accordance with ISO 27001.

## **ISO 27002**

The ISO 27002 standard goes beyond control objectives and describes the actual controls that an organization may implement to meet cybersecurity objectives. ISO designed this supplementary document for organizations that wish to:

* Select information security controls
* Implement information security controls
* Develop information security management guidelines


## **ISO 27701**

Whereas ISO 27001 and ISO 27002 focus on cybersecurity controls, ISO 27701 contains standard guidance for managing privacy controls.

> **NOTE:** It is important to remember that ISO 27001 convers cybersecurity and ISO 27701 covers privacy.

## **ISO 31000**

ISO 31000 provides guidelines for risk management programs. This document is not specific to cybersecurity or privacy but covers risk management in a general way so that it may be applied to any risk,

# **Security Control Verification and Quality Control**

Quality control procedures verify that an organization has sufficient security controls in place and that those security controls are functioning properly. Every security problem should include procedures for conducting regular internal tests of security controls and supplement those informal tests with formal evaluations of the organization's security program. Those evaluations may come in two different forms: audits and assessments.

Audits are formal reviews of an organization's security program or specific complaince issues conducted on behalf of a third party. Audits require rigorous, formal testing of controls and result in a formal statement from the auditor regarding the entity's complaince. Audits may be conducted by internal audit groups at the request of management or by external audit firms, typically at the request of an organization's governing body or a regulator.

Organizations providing services to other organizations often hire an independent assessor to perform a service organization controls (SOC) audit under the American Institute of Certified Public Accountants (AICPA) Statement on Standards for Attestation Engagements 18 (SSAE 18). There are three different categories of SOC assessments:

* **SOC 1 engagements.** It assess the organization's controls that might impact the accuracy of financial reporting.
* **SOC 2 engagements.** It assess the organization's controls that affect the security (confidentiality, integrity, and availability) and privacy of information stored in a system. SOC 2 audit results are confidential and are normally shared ouside the organization under an NDA.
* **SOC 3 engagements.** It also assess the organization's control that affect the security (confidentiality, integrity, and availability) and privacy of information stored in a system. However, SOC 3 audit results are intended for public disclosure.

In addition to the three categories of SOC assessment, there are two different types of SOC report. Both reports begin with providing a description by management of the control put in place. They differ in the scope of the opinion provided by the auditor:

* **Type 1 reports.** Provide the auditor's opinion on the description provided by management and the suitability of the design of the controls.
* **Type 2 reports.** Go further and also provide the auditor's opinion on the operating effectiveness of the controls. That is, the auditor actually confirms that the controls are functioning properly.

Assessments are less formal reviews of security controls that are typically requested by the security organization itself in an effort to engage in process improvement. During an assessment, the assessor typically gathers information by interviewing employees and taking them at their word, rather than performing the rigorous independent testing associated with an audit.

# **Benchmarks and Secure Configuration Guides**

The NIST and ISO frameworks are high-level descriptions of cybersecurity and risk management best practices. They don't offer practical guidance on actually implementing security controls. However, government agencies, vendors, and industry groups publish a variety of benchmarks and secure configuration guides that help organizations understand how they can securely operate commonly platforms, including OS, web servers, application servers, and network infrastructure devices.

These benchmarks and configuration guides get down into the nitty-gritty details of securely operating commonly used systems.

## **What are CIS Benchmarks?**

The Center for Internet Security (CIS) publishes a set of guidelines called CIS Benchmarks that aim to provide best practices for secure configuration of various IT systems, software, networks, and cloud infrastructure. Currently, CIS Benchmarks have more than 140 guidelines categorized into seven core technology areas. To develop these guidelines, CIS follows a consensus-based process that involves communities of cybersecurity professionals and subject matter experts globally. These experts continuously identify, refine, and validate the best security practices for their specific areas of focus, which form the basis of the CIS Benchmarks.

## **About the Center for Internet Security (CIS)**

The Center for Internet Security (CIS) is a nonprofit organization that was established in 2000 with a goal of developing best practice solutions for cyber defense. It is driven by a global IT community and has produced several free tools and solutions for enterprises of all sizes to strengthen their cybersecurity readiness. 

CIS is most well-known for releasing the CIS Controls, a guide of 20 safeguards and countermeasures for effective cyber defense that provides a checklist for organizations to reduce their cyber-attack surface. The CIS Benchmarks reference these controls to provide recommendations for better-secured system configurations.

## **How are CIS Benchmarks organized?**

Each CIS Benchmark includes multiple configuration recommendations based on one of two profile levels. Level 1 benchmarks provide easier-to-implement base-level configurations with minimal impact on business functionality, while level 2 benchmarks are intended for high-security environments and require more planning to implement.

There are seven core categories of CIS Benchmarks:

* **Operating systems benchmarks.** They cover the security configurations of core operating systems like Windows, Linux, and Apple OSX. 
* **Server software benchmarks.** They cover widely used server software, including Microsoft Windows Server, SQL Server, VMware, Docker, and Kubernetes.
* **Cloud provider benchmarks.** They address security configurations for popular public clouds, including Amazon Web Services (AWS), Microsoft Azure, Google, IBM, and others.
* **Mobile device benchmarks.** They address mobile operating systems like iOS and Android. 
* **Network device benchmarks.** They offer general and vendor-specific security configuration guidelines for network devices from various brands.
* **Desktop software benchmarks.** They cover security configurations for commonly used desktop software applications, including Microsoft Office and Exchange Server, Google Chrome, Mozilla Firefox, and Safari Browser. 
* **Multi-function print device benchmarks.** They outline security best practices for configuring multi-function printers in office settings.

## **CIS Hardened Images**

The Center for Internet Security (CIS) also provides pre-configured Hardened Images to enable companies to perform computing operations at a lower cost without additional hardware or software investments. Hardened Images are highly secure virtual images that significantly reduce the security vulnerabilities that can lead to a cyberattack. 

CIS Hardened Images have been designed and configured to comply with CIS Benchmarks and Controls and are recognized as fully compliant with various regulatory compliance organizations. These images are available for deployment in nearly all major cloud computing platforms and are easy to manage.

## **CIS Benchmarks and regulatory compliance**

The CIS Benchmarks are mapped to various security and data privacy regulatory frameworks, such as NIST, PCI DSS, HIPAA, and ISO/EIC 2700. Organizations operating in regulated industries can achieve significant progress towards compliance by following the CIS Benchmarks. CIS Controls and CIS Hardened Images can also help support an organization's compliance with GDPR.

# **Benefits of CIS Benchmarks**

CIS Benchmarks provide enterprises with regularly updated guidance from a global community of IT and cybersecurity professionals for securing various areas of their IT infrastructure. The benchmarks also offer compliance management consistency, flexibility for adopting new cloud services and executing digital transformation strategies, and easy-to-deploy configurations to improve operational efficiency and sustainability. Enterprises are free to make their own choices regarding security configurations, but CIS Benchmarks provide a comprehensive resource for best practices in cybersecurity.

# **Questions**
***

## **1. What are three benefits of following CIS Benchmarks?**

* Regulatory compliance support
* Flexibility for adopting new cloud services
* Increased cybersecurity readiness

## **2. What are the seven core categories of CIS Benchmarks?**

* Operating systems benchmarks
* Server software benchmarks
* Cloud provider benchmarks
* Mobile device benchmarks 
* Network device benchmarks
* Desktop software benchmarks
* Multi-function print device benchmarks
    
## **3. How would you convince your manager that applying CIS Benchmarks could fast-track your organization’s compliance?**

To convince my manager that applying CIS Benchmarks could fast-track your organization's compliance I probably would mention about the way CIS Benchmarks are capable of aligning with various security and data privacy regulatory frameworks, including the NIST Cybersecurity Framework, PCI DSS, HIPAA, and ISO/EIC 2700, their flexibility and operational efficiency.

Additonally I could also highlight the great guidelines that CIS Benchmarks provide. By following these best practices, organizations can significantly reduce their cyber-attack surface and improve their overall cybersecurity readiness.

# **References**
***

[CIS Benchmarks](https://www.ibm.com/topics/cis-benchmarks)
    
