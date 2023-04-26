# **Introduction**
***

[Date: 2023/04/26]

In this Class 07: Learning Journal, I am going to talk about the main ideas/concepts covered in the cryptographic ciphers lecture.

After that, I am going to make a refletion based on the question referred at the end of this page.

# **Today I Learned**
***

From [Wikipedia](https://en.wikipedia.org/wiki/Cipher), in [cryptography](https://en.wikipedia.org/wiki/Cryptography), a cipher (or cypher) is an [algorithm](https://en.wikipedia.org/wiki/Algorithm) for performing [encryption](https://en.wikipedia.org/wiki/Encryption) or [decryption](https://en.wikipedia.org/wiki/Decryption)—a series of well-defined steps that can be followed as a procedure. An alternative, less common term is encipherment. To encipher or encode is to convert information into cipher or code.

Let's dive deep into some important concepts.

## **Cryptographic Ciphers**

Ciphers: Algorithms used for encryption or decryption.

There are two different types of classical ciphers:

* **Substitution Cipher.** Plaintext substituted for ciphertext. Examples: Caesar Cipher, ROT13, etc
* **Transposition Cipher.** Plaintext rearranged to form ciphertext. Example: Columnar transposition

There are two different key-based:

* Symmetric key algorithm
* Asymmetric key algorithm

There are two different input-based:

* Block cipher
* Stream cipher

## **XOR cipher**

* Additive cipher
* Common component of other ciphers
* The primary reason XOR is so udeful in cryptography is because it is "perfectly balanced"; for a given plaintext input 0 or 1, the ciphertext result is equally likely to be either 0 or 1 for a truly random key bit.

![imagem](https://user-images.githubusercontent.com/110473841/234712402-1b2a5da6-ac93-4e57-a165-298a0ca70477.png)

**Source:** [XOR operation](https://www.build-electronic-circuits.com/xor-gate/) 

## **Symmetric vs. Asymmetric**

### **Symmetric Encryption**

Two main types:

* Stream Cipher
* Block Cipher

It uses a single key to encrypt and decrypt data.

### **Asymmetric Encryption**

Commonly referred to as Public-Key Cryptography.

Widely used in certificate based authentication or PKI (Public Key Infrastructure)

![imagem](https://user-images.githubusercontent.com/110473841/234714161-15d9d9fe-4cc6-4668-ad89-245341257c5b.png)

## **Stream Ciphers**

* Start with a secret key or "seed"
* Generate a keying stream
* Combine the stream with plaintext to produce ciphertext
* German enigma machine, RC-4 and most pre-WWII ciphers were stream cuphers
* Difficult to truly generate "random" key stream XOR is typically used in most stream ciphers


## **Block Cipher**

* Groups data into blocks instead of bits. Typically block sizes are 64, 128 and 256 bits
* Whenever text smaller than block size is encrypted "padding" must be added to the data to help obscure it
* Usage: AES 256 is a 256 bit block cipher

Examples: Lucifer/DES, Rijindael/AES, Blowfish, etc

## **Ransomware**

Ransomware is a type of malware that upon execution will encrypt sectors of the targeted file server or hard disk.

* Key belongs only to the ransomware creator
* Payments to nation state actors may incur legal liability on the ransonware victim
* Increase data availability by securely backing up important data to an outside location

> Interesting notes from [Cybersecurity & Infrastructure Security Agency](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-291a): First seen in July 2021, BlackMatter is ransomware-as-a-service (Raas) tool that allows  the ransomware's developers to profit from cybercriminal affiliates (i.e., BlackMatter actors) who deploy it against victims. BlackMatter is a possible rebrand of DarkSide, a RaaS which was active from September 2020 through May 2021. BlackMatter actors have attacked numerous U.S.-based organizations and have demanded ransom payments ranging from $80,000 to $15,000,000 in Bitcoin and Monero.

## **Rootkit**

A rootkit is a set of software designed to access areas of a computer that are restricted.

Types:

* Hardware or firmware rootkit
* Bootloader rootkit
* Memory rootkit
* Application rootkit
* Kernel mode rootkit

## **Drive Encryption**

* Full disk encryption (FDE)

Encryption key secured with user password.

Secure storage for key in [TPM Trusted Platform Module](https://learn.microsoft.com/en-us/windows/security/information-protection/tpm/tpm-fundamentals) or USB thumb drive.

* Self-encrypting drives (SED)

Data/media encrytion key (DEK/MEK).

Authentication key (AK) or key encrypting key (KEK).

Opal specification compliant.

## **FDE Tools in Windows**

BitLocker is a "data protection feature that integrates with the OS and addresses the threats of data theft or exposure from lost, stolen, or inappropriately decommisioned computers."

* Supports FDE on Windows Systems
* Requires TPM chip on system
* Operated via GUI or Powershell 
* Preinstalled on Windows 10 Pro

## **Encryption in Linux**

**Linux Unified Key Setup (LUKS)** is a disk encryption specification created in 2004 intended for Linux OS. Provides a common standard for Linux hard disk encryption

**eCryptfs** is a Linux stacked file system (not a FDE solution). USeful for encryption needs over entire directories in Linux. Capable of creating encrypted directory and mounting it on any directory. Stores crytographic metadata on file headers.




# **Reflection**
***

## **Motivation and goals are an important part of adult learning; so is adapting to and gaining insight from things you did not anticipate. What would you say is the most unexpected part of this experience, and how have you learned from it?**

I would not say that I had an unexpected part of this experience. I am loving it and since day one I knew it. Indeed, as a cybersecurity practitioner and electronics, telecommunication and computers enginner I need to be able to adapt and I will definitely face some unexpected security vulnerabilities and technical issues that require problem-solving skills and critical thinking to overcome. So, it is important to start strengthening problem-solving skills, gaining insight and adapt.
