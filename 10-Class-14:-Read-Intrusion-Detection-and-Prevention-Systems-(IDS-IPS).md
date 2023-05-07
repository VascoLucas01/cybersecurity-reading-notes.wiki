# **Introduction**
***

Intrusion Detection and Prevention Systems are crucial security measures that organizations use to detect and prevent unauthorized access to their computer systems and networks. It works by monitoring network traffic, identifying potential security breaches, and taking action to prevent or mitigate the impact of the intrusion. These systems use a variety of techniques, such as signature-based detection, anomaly-based detection, and behavior-based detection, to detect potential threats. It is an essential component of an organization's cybersecurity strategy, and their implementation can help prevent data breaches, minimize the impact of cyber attacks, and protect the confidentiality, integrity, and availability of critical information.

# **What Is an Intrusion Detection System?**
***

An IDS is designed to detect and identify incidents and potential threats in a system or network. While a firewall is responsible for preventing malicious attacks, an IDS monitors traffic to detect suspicious or nefarious activity. When an IDS detects such activity, it notifies the system administrator. The IDS is a visibility tool that consists of a management console and sensors that sit off to the side of the network. If the sensors encounter something that matches a previously detected attack signature, they report the activity to the console. The IDS can detect infections, spyware, key loggers, security policy violations, unauthorized clients and servers, accidental information leakage, and even configuration errors.

# **Intrusion Detection Systems vs. Intrusion Prevention Systems (IPS)**
***

IPS functions similarly to IDS as it monitors, logs, and reports activities. However, IPS is capable of not only detecting but also blocking potential threats automatically, without requiring intervention from the system administrator. Unlike IDS, IPS can prevent attacks by stopping the traffic that is recognized as malicious or suspicious. However, if the IPS is not correctly configured, it can also block legitimate traffic, which can negatively affect the system's overall performance. Therefore, IPS is not suitable for all applications and must be configured and tuned carefully to prevent false positives and negative outcomes.

# **Network Intrusion Detection Systems vs. Host Intrusion Detection Systems (HIDS)**
***

NIDS monitors network traffic in real-time by analyzing packet headers, while HIDS monitors the system's audit logs and events, comparing new entries to attack signatures. NIDS does not require software loaded on the hosts in the network, making it easier and cheaper to implement than HIDS. NIDS can detect incidents in real-time, leaving evidence that an attacker may otherwise try to erase. On the other hand, HIDS is capable of identifying some attacks that NIDS may miss, such as unauthorized changes to the system files. However, it is resource-intensive and requires additional hardware. An NIDS can produce more false positives than HIDS because it operates in real-time. Hybrid NIDS and HIDS solutions are also available that combine aspects of both systems and can be useful in different scenarios.

# **Pros of Network Intrusion Detection Systems:**
***

* They Can Be Tuned to Specific Content in Network Packets
* They Can Look at Data in the Context of the Protocol
* They Can Qualify and Quantify Attacks
* They Make It Easier to Keep Up With Regulation
* They Can Boost Efficiency

# **Cons of Network Intrusion Detection Systems:**
***

* They Will Not Prevent Incidents By Themselves
* An Experienced Engineer Is Needed to Administer Them
* They Do Not Process Encrypted Packets
* IP Packets Can Still Be Faked
* False Positives Are Frequent
* They Are Susceptible to Protocol Based Attacks
* The Signature Library Needs to Be Continually Updated to Detect the Latest Threats

[Source](https://www.rapid7.com/blog/post/2017/01/11/the-pros-cons-of-intrusion-detection-systems/)

# **Questions**
***

## **1. List 2 differences between firewalls and an IDS?**

Whereas firewalls prevent unauthorized access to a network by inspecting traffic and determining whether to permit or deny it based on predefined rules, IDS, on the other hand, detect potentially malicious network activity by monitoring network traffic for signs of intrusion or attack.

Additionally, firewalls work at the network layer, filtering traffic based on the source and destination IP addresses and port numbers. IDS works at the application layer, analyzing the content of the traffic and comparing it to known attack signatures.

## **2. Under what circumstances would you choose a network-based IDS over a host-based IDS?**

Network-based IDS (NIDS) are useful in situations where there are many hosts to monitor and you do not want to install software on each host. NIDS can monitor an entire network segment for suspicious traffic and raise alarms based on predefined rules. If you have many hosts with different operating systems, NIDS may be a better option as it does not need to be installed on each host, whereas Host-based IDS (HIDS) require software to be installed on every host.

## **3. Name 3 major drawbacks of a NIDS?**

* False Positives Are Frequent
* They Do Not Process Encrypted Packets
* They Will Not Prevent Incidents By Themselves