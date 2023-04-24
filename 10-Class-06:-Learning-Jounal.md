# **Introduction**
***

[Date: 2023/04/21 && 2023/04/24]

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

## **Data Transmission Security**

Nowadays, it is important to know how to secure our data. Let's see some content about data in motion.

### **Data in Motion**

* **Data Confidentiality.** Examples: Personal Identifiable Information (PII), customer lists, key employee salaries, marketing strategies, source codes, etc
* **Data Integrity.** Data remains unchanged, or if changed, you can be made aware
* **Data source authenticity.** The data actually came from who it claimed to 

Data confidentiality is achieved with encryption; Data integrity is achieved with hashing, digital signatures; Data source authenticity is achieved with certificates.

### **MitM Attack**

* **What is a man-in-the-middle (MitM) attack?**

A MitM or on-path attack is where the threat actor gains a position between two hosts, and transparently captures, monitors, and relays all communication between the hosts.

* **How is a Man-in-the-Middle attack performed?**

Sniffing (Traffic Mirroring); Packet Traffic (Wireshark, tcpdump); Packet Alteration; MAC cloning.

* **Examples:**

Wi-Fi eavesdropping; Evil Twin; Email hojacking; IP spoofing

## **Data Transmission Protocols**

Data transmission security are security controls in order to mitigate or avoid security vulnerabilities.

### **Transport Layer Security (TLS)**

* Typically used with the HTTP application (reffered to as HTTPS or HTTP Secure).
* Can also be used to secure other application protocols and as a virtual private networking (VPN) solution
* Versions 1.3, 1.2, 1.1, 1.0

### **Downgrade attack**

* Man-in-the-middle tries to force the use of a weak cipher suite and SSL/TLS version
* TLS 1.3 is imprevious to downgrade attack

### **FTP vs SFTP**

* **File Transfer Protocol (FTP)** facilitates the transfer of files between hosts.

> Uses TCP/IP.

> Username/password authentication. Credentials sent in cleartext.

> Connection established on TCP port 21

* **Secure File Transfer Protocol (SFTP)** facilitates the secure transfer of files between hosts.

> Uses SSH.

> Username/password authentication. Credentials encrypted.

> Connection established on TCP port 22.

### **FTPS**

* Alternatively FTP can use TLS/SSL instead of SSH.

**Explicit TLS (FPTES)** uses the AUTH TLS command to upgrade an unsecure connection established over port 21 to a secure one. This protects authentication credentials. The data connection for the actual file transfers can also be encrypted (using the PROT command).

**Implicit TLS (FTPS)** negotiates an SSL/TLS tunnel before the exchange of any FTP commands. This mode uses the secure port 990 for the control connection.

### **SCP**

* **Secure Copy Protocol (SCP)** is a network protocol which supports file transfers between hosts on a network using SSH for data transfer.

Uses the same mechanisms as SSH for authentication.

Ensures the authenticity and confidentiality of the data in transit.

### **Secure Email Protocols**

* Email

Secure SMPT (SMTPS) -> Uses implicit TLS

Secure POP (POP3S) -> Secured version of POP; Uses TCP port 995

Secure IMAP (IMAPS) -> IMAP4 supports permanent connections to server; Multiple concurrent connections


# **Reflection**
***

## **Adults are motivated by internal forces rather than by external expectations, and your learning journal provides an outlet for considering and noting those internal forces. Which of your internal forces for learning can you concretely identify?**

As an adult with a busy schedule, finding time for learning can be challenging. However, many adults are motivated to continue their learning journey by intrinsic motivators, such as personal interests, passion, and a desire for self-improvement.

For example, as a cybersecurity enthusiast and electronics, telecommunications, and computer engineer, I am likely driven by a strong personal interest in these fields, and a desire to deepen my knowledge and expertise. Additionally, participating in a cybersecurity bootcamp shows that I am passionate about this subject and want to pursue a career in this field.

Other intrinsic motivators for adult learning may include a desire for personal growth, a sense of accomplishment, and a need for intellectual stimulation. These forces can push adults to carve out time for learning, despite their busy schedules.

In my own learning journey, I am able to concretely identify some of these internal motivators. For example, I am driven by a desire to develop specific skills or knowledge that will help my in my future career. 

By understanding my internal motivators, I can better prioritize my time and make room for learning, even in the midst of a busy schedule. My learning journal can serve as a helpful tool for reflecting on my motivations and tracking my progress as I continue on my learning journey.
