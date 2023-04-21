# **Introduction**
***

[Date: 2023/04/21]

In this Class 06: Learning Journal, I am going to talk about the main ideas/concepts covered in the security control and data file encryption lecture.

After that, I am going to make a refletion based on the question referred at the end of this page.

# **Today I Learned**
***

Security controls are essential measures that organizations put in place to protect their assets. The purpose of these controls is to minimize risks, prevent unauthorized access or use, and ensure the confidentiality, integrity, and availability of information. Effective security controls are critical in today's digital age, where cyber attacks and data breaches are becoming more sophisticated and prevalent. 

On the other hand, encryption is one of the most important security controls used to protect data from unauthorized access. It involves encoding information in a way that makes it unreadable to anyone without the proper decryption key. Encryption is used to protect sensitive information, such as financial data, passwords, and personal identifiable information. Without encryption, sensitive data could be easily intercepted and compromised by attackers, leading to serious consequences for individuals and organizations. Therefore, the use of security controls, including encryption, is crucial for protecting sensitive data and ensuring the safety and security of individuals and organizations in today's digital landscape.

## **Security Controls**

In AWS there is some few concepts that we should know about:

* An **Amazon Machine Image (AMI)** provides the information required to launch an instance.

> **1. Similar to OVAs in VirtualBox**

> **2. Customizable**

* AWS Marketplace
* Community AMIs

Community AMIs are important because it is possible to get images with preconfigured benchmarks according to CIS benchmarks.  

* **AMI hardening** involves configuring AMIs to prioritize security over mere convenience

> **NOTE:** when it comes to securing a system, the focus should always be on making it as secure as possible, rather than on making it easy to use or convenient

Before moving forward, let's answer the following question:

### **What are pre-hardened CIS AMIs?** 

These are AMIs that have already been configured to meet CIS standards.

* **AWS Config** is a "service that enables you to assess, audit, and evaluate the configurations of your resources"

> **1. Must be enable in order to run CIS benchmark assessments in Security Hub**

> **2. Pricing based on changes recorded**

## **Encryption**

Encryption can be used to protect data in all three of its states:

* **Data at rest.** This state means that the data is in some sort of persistent storage media, such as pen drives, databases, etc.
* **Data in transit (or data in motion).** The state when data is transmitted over a network. Examples include website traffic, remote access traffic, data being synchronized between cloud repositories.
* **Data in use (or data in processing).** The state when data is present in volatile memory, such as system RAM or CPU registers and cache.

Encryption is the act of transforming plaintext into ciphertext, so it ensures confidentiality.

Encryption uses a cipher, or mathematical algorithm, to transform readable plaintext into unreadable ciphertext. 

### **Ciphertext**
Ciphertext is the altered form of a plaintext message, so as to be unreadable for anyone except the intended recipients. 

* Something that has been turned into a secret
* Ensures data confidentiality

### **Plaintext**

Plaintext is human readable.

### **Decryption**

Decryption is the reverse process from encryption.

* Converts a ciphertext message back into plaintext through
* Uses a cryptographic algorithm and the appropriate key that was used to do the original encryption


### **Hashing**

Hashing is a process that generates a unique hash value for a given data.

* Can tarhet a file or a string, for example.
* Equal inputs -> Equal outputs
* Different inputs -> Different outputs
* Different lengths of input -> Equal lenghts of outputs

A hash value is a unique value that corresponds to the content of the file. Examples:

* Message Digest 5 (MD5)
* Secure Hashing Algorithm 1 (SHA-1)
* SHA-2
* NTLM
* LANMAN


# **Reflection**
***
