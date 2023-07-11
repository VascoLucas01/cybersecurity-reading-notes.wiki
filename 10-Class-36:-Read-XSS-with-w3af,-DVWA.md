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

Reflected XSS is a type of cross-site scripting vulnerability that occurs when an application takes data from an HTTP request and includes it in the immediate response without proper security measures. This allows an attacker to inject malicious scripts that are executed in the user's browser when they visit a specific URL constructed by the attacker.

In the given example, an insecure website has a vulnerability where it includes the data from an HTTP request directly in the response. An attacker can exploit this vulnerability by crafting a URL that contains a malicious script within the "message" parameter. When a user visits this URL, the script is executed within the user's browser, in the context of their session with the application. This gives the attacker the ability to perform any actions and access any data that the user has privileges for.

In summary, reflected XSS is a security vulnerability that allows attackers to inject and execute malicious scripts in a user's browser, potentially compromising their session and allowing unauthorized access to sensitive information.

# **Stored cross-site scripting**

Stored XSS, also known as persistent or second-order XSS, occurs when an application takes data from an untrusted source and incorporates it into subsequent HTTP responses without proper security measures. The untrusted data can come from various sources such as user-submitted comments, chat room nicknames, customer order details, or external sources like SMTP messages, social media posts, or network traffic.

In the given example, a message board application accepts user-submitted messages and displays them to other users. However, the application fails to adequately process the data, leaving it vulnerable to exploitation. An attacker can submit a malicious message containing a script that will be stored and displayed to other users. When other users view the message, the script will execute in their browsers, potentially compromising their sessions or accessing sensitive information.

In summary, stored XSS is a type of cross-site scripting vulnerability where an application includes untrusted data from various sources in its subsequent HTTP responses without proper security measures. This allows attackers to inject and execute malicious scripts that impact other users who view the compromised content, potentially leading to session hijacking or unauthorized data access.

# **DOM-based cross-site scripting**

DOM-based XSS, also known as DOM XSS, occurs when an application processes data from an untrusted source on the client-side using JavaScript in an unsafe manner, typically by directly manipulating the Document Object Model (DOM).

In the given example, the application retrieves the value from an input field using JavaScript and writes that value to an element in the HTML. However, if an attacker can control the input field's value, they can craft a malicious value that triggers the execution of their own script. The script can be embedded within the value and execute when the application updates the DOM, potentially leading to harmful actions.

In a typical scenario, the input field's value is derived from a part of the HTTP request, such as a query string parameter in the URL. This allows an attacker to deliver their attack by constructing a malicious URL, similar to how reflected XSS attacks are executed.

In summary, DOM-based XSS is a type of cross-site scripting vulnerability where an application processes untrusted data on the client-side using JavaScript and updates the DOM in an unsafe manner. Attackers can manipulate the input field's value to inject and execute malicious scripts, potentially causing harm when the application renders or updates the DOM.

# **What can XSS be used for?**

An attacker who exploits a cross-site scripting vulnerability is typically able to:

* Impersonate or masquerade as the victim user.
* Carry out any action that the user is able to perform.
* Read any data that the user is able to access.
* Capture the user's login credentials.
* Perform virtual defacement of the web site.
* Inject trojan functionality into the web site.

# **Impact of XSS vulnerabilities**

The impact of an XSS attack can vary depending on factors such as the application's nature, functionality, data involved, and the compromised user's status. The following scenarios illustrate the potential impact:

* **Brochureware Application:** If the application is a simple brochureware, where users are anonymous and all information is public, the impact of an XSS attack is typically minimal. Since there is no sensitive data or privileged user accounts involved, the consequences are limited.
* **Sensitive Data Application:** In applications that handle sensitive data like banking transactions, emails, or healthcare records, an XSS attack can have serious implications. The compromised script can manipulate or access the sensitive information, potentially leading to unauthorized access, data theft, or financial fraud.
* **Compromised User with Elevated Privileges:** If the compromised user has elevated privileges within the application, the impact of an XSS attack becomes critical. The attacker can exploit the vulnerability to gain full control of the vulnerable application, compromising not only the targeted user but also all other users and their data. This scenario can lead to significant security breaches and severe consequences.

# **How to find and test for XSS vulnerabilities**

Burp Suite's web vulnerability scanner is a powerful tool for identifying XSS vulnerabilities efficiently and effectively. Manually testing for reflected and stored XSS involves submitting unique input into various entry points of the application, locating where the input is returned in HTTP responses, and individually testing each location to identify potential JavaScript execution. This process helps determine the context of XSS and select suitable payloads for exploitation.

For DOM-based XSS originating from URL parameters, a similar approach is used, involving placing unique input in the parameter and searching the DOM using browser developer tools. Testing each location helps determine if it is vulnerable to exploitation. However, detecting other forms of DOM-based XSS, such as those involving non-URL-based input or non-HTML-based sinks, requires reviewing JavaScript code, which can be time-consuming.

Burp Suite's web vulnerability scanner combines static and dynamic analysis of JavaScript, making it a reliable tool for automating the detection of DOM-based vulnerabilities. This scanner significantly streamlines the process by efficiently identifying and highlighting potential XSS vulnerabilities.

In summary, the impact of an XSS attack depends on the application's characteristics, the sensitivity of the data involved, and the privileges of the compromised user. It can range from minimal impact in public, anonymous applications to serious consequences in systems handling sensitive information, and potentially critical outcomes when the attacker gains control of privileged accounts.

# **Content security policy**

Content security policy ([CSP](https://portswigger.net/web-security/cross-site-scripting/content-security-policy)) is a browser mechanism that aims to mitigate the impact of cross-site scripting and some other vulnerabilities. If an application that employs CSP contains XSS-like behavior, then the CSP might hinder or prevent exploitation of the vulnerability. Often, the CSP can be circumvented to enable exploitation of the underlying vulnerability.

# **Dangling markup injection**

Dangling markup injection is a technique that can be used to capture data cross-domain in situations where a full cross-site scripting exploit is not possible, due to input filters or other defenses. It can often be exploited to capture sensitive information that is visible to other users, including CSRF tokens that can be used to perform unauthorized actions on behalf of the user. 

# **How to prevent XSS attacks**

Preventing cross-site scripting (XSS) vulnerabilities involves filtering user input, encoding output data, using appropriate response headers, and implementing Content Security Policy (CSP). These measures collectively mitigate the risk of XSS attacks in different stages of application processing and help protect against malicious script injection.



# **Questions**

## **1. Explain how a cross-site scripting attack works in non-technical terms.**
## **2. What are the three types of XSS attacks?**
## **3. If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?**
## **4. What are some security controls that can be implemented to prevent XSS attacks?**


