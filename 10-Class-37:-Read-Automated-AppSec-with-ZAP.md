# **Introduction**

ZAP, which stands for Zed Attack Proxy, is a widely used open-source tool for security testing. It is designed to help identify vulnerabilities in web applications by simulating attacks and providing detailed reports on potential weaknesses. ZAP plays a crucial role in ensuring the security of applications by enabling developers, security testers, and organizations to proactively identify and address security flaws before they can be exploited by malicious actors. Its extensive range of features, including active and passive scanning, automated vulnerability detection, and an intuitive user interface, make ZAP an essential component of any comprehensive security testing strategy.

It is important to mention that this Class 37: Read Automated AppSec with ZAP is based on this [guide](https://www.zaproxy.org/getting-started/).

# **Security Testing Basics**

Software security testing involves assessing and testing a system to identify security risks and vulnerabilities, aiming to protect the system and its data. The process can be categorized into different types:

* **Vulnerability Assessment:** This involves scanning and analyzing the system to identify potential security issues without exploiting them.

* **Penetration Testing:** The system is subjected to simulated attacks by malicious actors to discover and exploit vulnerabilities.

* **Runtime Testing:** Security analysis and testing are conducted from an end-user perspective to evaluate the system's security during its operation.

* **Code Review:** The system's code undergoes a detailed review and analysis, specifically focusing on identifying security vulnerabilities.

It's important to note that risk assessment, which evaluates the severity of various risks and proposes mitigation strategies, is not considered a part of security testing but is often associated with it.

# **More About Penetration Testing**

Penetration Testing, also known as pentesting, involves simulating the actions of a malicious external attacker to infiltrate a system, steal data, or conduct denial-of-service attacks. It offers high accuracy by minimizing false positives, although it can be time-consuming. Pentesting serves multiple purposes, including testing defense mechanisms, validating response plans, and ensuring adherence to security policies. Automated pentesting plays a crucial role in continuous integration validation, helping to identify new vulnerabilities and regression issues in rapidly evolving and collaborative development environments.

# **The pentesting process**

Both manual and automated pentesting are used, often in conjunction, to test everything from servers, to networks, to devices, to endpoints. This document focuses on web application or web site pentesting.

Pentesting usually follows these stages:

* **Explore** – The tester attempts to learn about the system being tested. This includes trying to determine what software is in use, what endpoints exist, what patches are installed, etc. It also includes searching the site for hidden content, known vulnerabilities, and other indications of weakness.
* **Attack** – The tester attempts to exploit the known or suspected vulnerabilities to prove they exist.
* **Report** – The tester reports back the results of their testing, including the vulnerabilities, how they exploited them and how difficult the exploits were, and the severity of the exploitation.

## **Pentesting Goals**

"The ultimate goal of pentesting is to search for vulnerabilities so that these vulnerabilities can be addressed. It can also verify that a system is not vulnerable to a known class or specific defect; or, in the case of vulnerabilities that have been reported as fixed, verify that the system is no longer vulnerable to that defect."

# **Introducing ZAP**

Zed Attack Proxy (ZAP) is a free and open-source penetration testing tool developed by the Open Worldwide Application Security Project (OWASP). It is specifically designed for testing web applications and offers flexibility and extensibility. Acting as a "man-in-the-middle proxy," ZAP intercepts and analyzes messages exchanged between a browser and the web application, allowing modification if necessary before forwarding them. It can be used as a standalone application or as a daemon process, and can be configured to work with existing network proxies. ZAP caters to different skill levels, from developers to novice testers and security specialists. It supports multiple operating systems and Docker, and additional functionality can be accessed through the ZAP Marketplace. 

Being open-source, ZAP's source code is openly available for examination, enabling contributions, bug fixes, feature additions, pull requests, and the creation of add-ons to support specific use cases.


# **Questions**

## **1. What are the three common stages of the Penetration Testing process and what tasks are performed at each one?**

* Explore
* Attack
* Report

## **2. Explain a “main-in-the-middle proxy” in non-technical terms.**

A "man-in-the-middle proxy" can be understood as a mediator between two parties, intercepting and inspecting the communication between them. In non-technical terms, imagine you have two friends passing notes to each other in class. Now, imagine you position yourself in between them and intercept each note they exchange. As the "man-in-the-middle," you have the ability to read, modify, or even replace the contents of the notes before passing them on to their intended recipients. In the context of cybersecurity, a man-in-the-middle proxy refers to a tool or system that intercepts and analyzes the communication between a user's device (such as a browser) and a web application, allowing for monitoring, modification, or analysis of the exchanged data.

## **3. What are the 2 spiders available for use in ZAP?**

* Traditional Spider: This spider examines the HTML in responses from the web application to discover links. It is fast but may not be as effective for web applications that use AJAX (Asynchronous JavaScript and XML) to generate links dynamically.

* AJAX Spider: Specifically designed for AJAX applications, this spider works by invoking browsers to follow the links generated by the web application. It explores the application by simulating user actions and interactions. Although slower than the traditional spider, it is more effective when dealing with AJAX-based web applications.


## **4. What situations are they best suited for?**

The traditional spider in ZAP is best suited for basic web applications where links are primarily generated in the HTML responses. On the other hand, the AJAX spider is more effective for exploring AJAX-based web applications that generate links dynamically using JavaScript. It simulates user actions and can navigate through complex and interactive web applications. Depending on the nature of the application being tested, either one or both spiders can be used to achieve comprehensive coverage during the exploration phase.