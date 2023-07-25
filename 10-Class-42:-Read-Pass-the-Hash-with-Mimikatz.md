# **Introduction**

Mimikatz was initially developed as a proof of concept to expose vulnerabilities in Microsoft's authentication protocols. However, it unintentionally became one of the most popular and widely used tools by threat actors over the last two decades. Wired.com dubbed it as "one of the world's most powerful password stealers." IT professionals responsible for securing Windows networks must closely monitor the latest developments related to Mimikatz to understand how hackers may exploit the tool to infiltrate networks.

# **What is Mimikatz?**

Mimikatz is an open-source application that enables users to view and save authentication credentials, including Kerberos tickets. It works on current Windows versions and offers various network attacks to assess vulnerabilities. Attackers frequently utilize Mimikatz to steal credentials and gain elevated privileges, as it often bypasses endpoint protection and antivirus systems. On the other hand, penetration testers use Mimikatz to identify and exploit vulnerabilities in networks, helping organizations address and fix these security gaps.

# **What can Mimikatz do?**

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/76c623ff-a5ee-44ea-8f40-58c2c2380ce7)

Mimikatz, initially demonstrating a single Windows authentication system vulnerability, now exposes multiple vulnerabilities. It can perform various credential-gathering techniques, such as 

* **pass-the-hash**

> Windows used to store password data in an NTLM hash. Attackers use Mimikatz to pass that exact hash string to the target computer to log in. Attackers don’t even need to crack the password — they just need to use the hash string as-is. It’s the equivalent of finding the master key to a building on the lobby floor. You need just that one key to get into all the doors.



, **pass-the-ticket**, **overpass-the-hash** (pass-the-key), **Kerberoast golden tickets**, **Kerberoast silver tickets**, and **pass-the-cache**. These techniques allow attackers to gain unauthorized access to systems and networks without needing to crack passwords, making it highly potent for unauthorized entry. Additionally, Mimikatz enables impersonation and manipulation of Kerberos tickets, granting attackers elevated privileges, including domain admin credentials.

