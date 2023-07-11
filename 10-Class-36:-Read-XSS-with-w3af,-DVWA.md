# **Introduction**

Cross-Site Scripting (XSS) is a critical security vulnerability that cybersecurity professionals need to prioritize protecting against. XSS occurs when attackers inject malicious scripts into web pages viewed by users, exploiting the trust placed in the affected website. This allows them to execute arbitrary code in the victim's browser, potentially leading to various malicious activities such as stealing sensitive information, hijacking user sessions, or distributing malware. XSS attacks are prevalent and can affect a wide range of web applications, making them a significant concern for cybersecurity. By understanding and implementing robust defenses against XSS, security professionals can safeguard users' data, maintain the integrity of web applications, and prevent serious consequences associated with this type of attack. Measures such as input validation, output encoding, and utilizing secure development practices play a crucial role in mitigating XSS vulnerabilities and ensuring a safer browsing experience for users.

# **What is cross-site scripting (XSS)?**

Cross-Site Scripting (XSS) is a web security vulnerability that enables attackers to compromise user interactions with a vulnerable application. It bypasses the same origin policy, which separates different websites. With XSS, attackers can impersonate users, perform actions on their behalf, and access their data. If the victim user has elevated privileges, the attacker may gain complete control over the application's functionality and data.

# **XSS proof of concept**

Confirming most types of XSS vulnerabilities involves injecting a payload that executes arbitrary JavaScript in your own browser. The common practice is to use the alert() function because it is concise and noticeable upon successful invocation. However, starting from Chrome version 92 (since July 20th, 2021), alert() cannot be called from cross-origin iframes, which are utilized in advanced XSS attacks. As an alternative, the print() function is recommended for Proof of Concept (PoC) payloads. This change has been acknowledged in affected labs and instructions, ensuring compatibility with Chrome's new behavior.

# **What are the types of XSS attacks?**

There are three main types of XSS attacks. These are:

* Reflected XSS, where the malicious script comes from the current HTTP request.
* Stored XSS, where the malicious script comes from the website's database.
* DOM-based XSS, where the vulnerability exists in client-side code rather than server-side code.

# **Reflected cross-site scripting**

# **Questions**

## **1. Explain how a cross-site scripting attack works in non-technical terms.**
## **2. What are the three types of XSS attacks?**
## **3. If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?**
## **4. What are some security controls that can be implemented to prevent XSS attacks?**


