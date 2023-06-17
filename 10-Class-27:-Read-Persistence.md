# **Introduction**

Empire is a post-exploitation framework. It’s a pure PowerShell agent, focused solely on python with cryptographically-secure communications with the add-on of a flexible architecture. Empire has the means to execute PowerShell agents without the requirement of PowerShell.exe. It can promptly employ post-exploitable modules, which covers a vast range from ranging from keyloggers to mimikatz, etc. This framework is a combination of the PowerShell Empire and Python Empire projects; which makes it user-friendly and convenient. PowerShell Empire came out in 2015 and Python Empire came out in 2016. It is similar to Metasploit and Meterpreter. But as it is command and control tool, it allows you to control a PC much more efficiently.

# **Questions**

## **1. What is one of the major advantages of PowerShell Empire?**

One major advantage of PowerShell Empire is its extensive library of post-exploitation modules. These modules provide a wide range of capabilities and tools that can be used to maintain persistence, escalate privileges, gather intelligence, and carry out various post-exploitation activities. This flexibility and breadth of functionality make PowerShell Empire a powerful tool for attackers.

## **2. What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?**

The use of PowerShell Empire falls under the "Exploitation" phase of the Cyber Kill Chain. It is typically employed after the initial compromise of a target system and serves as a means to execute malicious actions and maintain control over the compromised environment.

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/8afb7268-c43e-4696-af04-899b28331d6f)


## **3. What are the four main components needed to pull off an attack using PS Empire?**

* **Listener:** A listener is set up on the attacker's machine to receive the incoming connections and communication from the compromised systems. It acts as a command-and-control (C2) server.

* **Stager:** A stager is responsible for initiating the initial connection between the compromised system and the attacker's listener. It is often delivered through various techniques, such as malicious documents, exploit kits, or social engineering.

* **Agent:** Once the initial connection is established, an agent is deployed on the compromised system. The agent serves as the implant that allows the attacker to execute commands and control the compromised system remotely.

* **Modules:** PowerShell Empire provides a wide range of modules that can be loaded and executed on the compromised systems. These modules offer various functionalities, including lateral movement, privilege escalation, data exfiltration, and persistence.
