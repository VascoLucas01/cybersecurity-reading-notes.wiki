# **Introduction**

In this Class 43: Read Sniffing and Evasion will cover several points:

* What is Sniffing?
* What is a Network Packet Sniffer?
* Purpose of Sniffing
* Type of Sniffing
* Recommendations
* What is Sniffing Attack in System Hacking?
* Sniffing Attack

All of the topics above were based on an article that can be viewed [here](https://www.geeksforgeeks.org/what-is-sniffing-attack-in-system-hacking/).

# **What is Sniffing?**

Sniffing is a process of monitoring and capturing data packets passing through given network by employing a Network Packet Sniffer/Analyzer.

# **What is a Network Packet Sniffer?**

A Network Packet Sniffer is a program that can record all network packets that travel past a given network interface, on a given computer, on a network. Its composed of 2 halves. Which incorporates a network adapter that connect the sniffer to the existing network and software programs that provides a way to log, see, or analyze the data collected by the device.

# **Purpose of Sniffing**

Sniffing are utilized by the network administrator to monitor and troubleshoot network traffic. Attackers can use sniffers to capture data packets containing sensitive information such as data on protocols, password from unencrypted login sessions, account information etc.

Type of attacks that use sniffing data, protocols and packets as modus operandi can include, however do not seem to be restricted to:

* **Spoofing attacks:** Packets analysers can be used to collect information about the users and devices that connected to a network that the attacker intends to spoof
* **Session side jacking:** In this type of attack, packet sniffers are used to steal session cookies in order to impersonate other users
* **Man-in-the-middle attacks:** Attackers will use network analysers to intercept messages between two parties and then forge messages from party to party

# **Methodology**

Sniffers are often hardware or software installed in the sniffer's system. By placing a packet sniffer on a network in promiscous mode, which refers to the distinctive way of Ethernet hardware network interface cards (NICs) that allows it to receive all traffic on the network even if the packets are not addressed to it. By exploiting it, a malicious actor can capture data packets sent through the network and analyze all the network traffic.

# **Type of Sniffing**

## **Active Sniffing**

Sniffing in the switch is an active sniffing. The switch is used to regulate the flow of data between its ports by monitoring the MAC address on each port, which helps it to pass data only to intended target. In order to capture the traffic between targets, sniffers must inject traffic into the LAN in order to enable sniffing of the traffic. This can be done in various ways and techniques, such as:

* MAC Flooding
* DHCP Attacks
* DNS Poisoning
* Spoofing Attacks
* ARP Poisoning

## **Passive Sniffing**

This is the process of sniffing through the hub. Any traffic that is passing through the non-switched or unbridged network segment can be seen by all machines on that segment. Sniffers operate at the data link layer of the network. Any data sent across the LAN is sent to each machine connected to the LAN. This is called passive since sniffers placed by the attackers passively wait for the data to be sent and capture them.

# **Recommendations**

* Secure protocols should be used whenever attainable to ensure that data is encrypted before being transmitted across a network
* Networks should be built with switch technology rather than hub technology whenever possible
* Utilizing remote computing technology to ensure that all data is encrypted before being transmitted across a network
* Regularly test the netowrk against sniffing

# **What is Sniffing Attack in System Hacking?**

In system hacking, a sniffing attack is a denial-of-service attack that involves capturing network packets and then either repeatedly sending them to a victim machine or replaying them back to the sender with modifications. Sniffers are utilized as tools for analyzing traffic patterns without causing more intrusive or damaging attacks. They help attackers gain insights into network behavior without directly compromising the system.

# **Sniffing Attack**

In a sniffing attack, the objective is to capture network traffic and extract sensitive information, such as passwords or passphrases. For instance, an attacker may target an SSH private key that has been compromised. During the attack, a sniffer tool captures SSH packets that contain encrypted versions of passwords entered by users at their terminals.

The term "sniffing" is generally defined as the act of capturing and analyzing network traffic, often for espionage or sabotage purposes. However, the definition provided in RFC 2301 may not fully apply to UNIX-based systems. On UNIX-based systems, any traffic can be sniffed as long as the attacker has access to network interfaces (NIC) or has the ability to modify packets during transmission. Special programs like tcpdump, tcpflow, or LanMon can be used for sniffing, allowing an attacker to inspect packets remotely when connected to an appropriate port.

**ARP spoofing** is another type of sniffing attack where an attacker sends forged Address Resolution Protocol (ARP) messages to the Ethernet data link layer. These forged messages associate a victim machine's IP address with a different MAC address, redirecting the victim's traffic through an attacker-controlled host. This technique can be used for session hijacking and can also be leveraged for denial-of-service attacks, such as the Smurf attack, which involves flooding the network.

IP packets consist of an IP header and an Ethernet header encapsulating the payload. Together, these headers are commonly referred to as a "packet" in the context of internet communications. An attacker can view and modify an IP packet's IP header without accessing its payload, which can be useful for carrying out various attacks.

The Ethernet header contains crucial information, including the destination MAC address (the hardware address of the recipient machine) and the Ether Type field, indicating the type of service requested (e.g., precedence or flow control). In certain cases, the Ether Type field may be set to "0xFFFF," indicating that no service fields were included for the Ethernet frame. This setting was used in Cisco's implementation prior to version 8.0.

Overall, sniffing attacks pose significant security risks as they enable attackers to intercept sensitive information and potentially compromise systems and networks. To protect against such attacks, it is crucial to implement robust security measures, including encryption, intrusion detection systems, and regular security audits.

# **Questions**

## **1. Explain a Sniffing attack using non-technical terms.**

Imagine you are sending secret messages to your friend through a postman. The postman's job is to deliver the messages securely without reading them. Now, imagine there's a nosy neighbor who secretly intercepts the postman's deliveries and reads your messages. This is similar to what happens in a sniffing attack on computer networks. Instead of postman, we have data packets traveling through the internet. An attacker uses a special tool to "sniff" or intercept these packets, trying to read the information inside, like passwords or sensitive data. The attacker can then use this stolen information for malicious purposes.

## **2. What are the two types of sniffing attacks and what are some pros and cons of each approach?**

### **Passive Sniffing**

* Pros: Passive sniffing is stealthy and doesn't actively interfere with the network. It allows attackers to collect data without leaving traces, making it harder to detect.
* Cons: Since it doesn't interfere with the network, passive sniffing is slower in capturing large amounts of data. However, it's still effective in gathering sensitive information over time.

### **Active Sniffing**

* Pros: Active sniffing is more aggressive and can capture data faster than passive sniffing. It allows attackers to manipulate traffic, leading to quicker data collection.
* Cons: The aggressive nature of active sniffing can trigger alarms in intrusion detection systems, making it more likely to be detected. It also increases the risk of network disruptions or suspicious activities.

## **3. How does encryption protect traffic against sniffing attacks?**

Encryption acts like an unbreakable code for your sensitive data. When data is encrypted before being sent through the internet, it becomes unreadable to anyone who doesn't have the right "key" to decipher it. In the context of sniffing attacks, even if an attacker manages to intercept the encrypted data packets, they won't be able to understand the information inside without the proper decryption key. This means that even if the attacker gets their hands on your intercepted messages, they will only see a jumble of characters, ensuring that your sensitive information remains secure. Encryption plays a crucial role in safeguarding data from being exploited during sniffing attacks, making it an essential tool for protecting online communication and transactions.