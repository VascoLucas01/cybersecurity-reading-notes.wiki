# **Introduction**
***

# **Today I Learned**
***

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