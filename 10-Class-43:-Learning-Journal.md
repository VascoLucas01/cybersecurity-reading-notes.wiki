# **Introduction**

[Date: 2023/07/28]

In this Class 43: Learning Journal, I am going to talk about the main ideas/concepts covered in the pass the hash with traffic sniffing with Ettercap lecture.

# **Today I Learned**

## **Traffic Sniffing with Ettercap**

### **Traffic Sniffing**

Man-in-the-middle attacks occur when the adversary positions themselves between multiple network devices to perform either network sniffing (passive) or transmitted data manipulation (active).

* MITRE ATT&CK technique T1557, under tactic Credential Access
* Abuses common networking protocols that facilitate network traffic flow
* Can be used to deny traffic, resulting in a denial of service attack

Goals:

* Information gathering
* Ideal - Gather admin credentials

Sniffing is the process of monitoring and capturing all the packets passing through a network using tools.

* In passive sniffing traffic is observed but not altered
* In active sniffing traffic may also be altered to suit the attack technique

Collision domain determine what ports can see your traffic.

### **Vulnerable Protocols**

Vulnerable protocols:

* HTTP (port 80): Hypertext transfer protocol is used at layer 7 of the OSI model and lacks encryption to ensure confidentiality; HTTPS (port 443) instead encrypts traffic as it leaves layer 7
* TELNET (port 23): Unencrypted predecessor to SSH
* FTP: TCP port 20, 21; Plaintext username and password authentication; uncrypted data in motion; Securable using SSL/TLS or its sucessor, SSH file transfer protocol (SFTP)
* POP (download mailserver -> client): TCP port 110; Post office protocol uses plaintext communications; Succeeded by POP2 and POP3 which introduce additional security
* SNMP (UDP ports 161, 162): Simple network management protocol is used for managing network devices; Traps are used to capture SNMP communication; SNMPv1 uses community strings for performing client authentication which act as passwords sent in plaintext; Use the latest version, SNMPv3, for encryption

### **HTTPS Decryption**

HTTPS (port 443)

* Not considered vulnerable to MiTM
* If encryption key is obtained, checkmate!

How can HTTPS keys be obtained?

* Option 1: Session Keys Log file: Web browser must be configured to dump keys to a log file
* Requires a foothold on the target machine

Option 2: Private Key of the Web Server

### **DNS Cache Poisoning**

DNS cache poisoning is the act of entering false information into a DNS cache, so that DNS queries return an incorrect response and users are directed to the wrong websites.

* Incorrect DNS information remains in cache until the time to live (TTL) expires, or until it is removed manually

### **ARP Poisoning**

Address resolution protocol (ARP) translates Internet Protocol (IP) addresses to a Media Access Control (MAC) address, and vice-versa.

* Devices use ARP to contact the router or gateway for internet access

In address resolution protocol (ARP) poisoning, also known as ARP spoofing, attacker changes a MAC address associated with the impersonated IP by altering targeted computer's ARP cache with a forged ARP request and reply message.

### **Ettercap**

Ettercap is a comprehensive toolkit for man-in-the-middle attacks:

* Sniffing of live connections
* Content filtering
* Active & passive protocol dissection
* Network and host analysis capabilities

Sniffing tool has two modes:

* In unified mode (default), sniffs packets that pass through a single interface
* In bridged mode, it uses two network interfaces and forward the traffic from one to the other while performing sniffing and content filtering 




