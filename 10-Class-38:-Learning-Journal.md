# **Introduction**

[Date: 2023/07/17]

In this Class 38: Learning Journal, I am going to talk about the main ideas/concepts covered in theBurp Suite lecture.

After that, I am going to make a refletion based on the question referred at the end of this page.


# **Today I Learned**

## **Injection**

Injection such as SQL, NoSQL, OS, and LDAP injection, occur when untrusted data is sent to an interpreter as part of a command or query.

* Attacker's hostile data tricks interpreter into executing unintended commands or accessing data without proper authorization

## **Broken authentication**

Broken authentication occurs when Application functions related to authentication and session management are implemented incorrectly.

* Attackers can compromise passwords, keys, or session tokens, or to exploit other implementation flaws to assume other users' identities (temprarily or permanently)
* Session hijacking occurs when the attacker takes over a legitimate web session

## **Sensitive Data Exposure**

Many web applications and APIs do not properly protect sensitive data, such as financial, healthcare, and PII, thus resulting in Sensitive data exposure.

* Attackers may steal or modify such weakly-protected data to conduct credit card fraud, identity theft, or other crimes
* Sensitive data may be compromised without extra protection, such as encryption at rest or in transit, and requires special precautions when exchanged with the browser

## **Broken Access Control**

Broken access control occurs when restriction on what authenticated users are allowed to do are often not properly enforced.

* Attackers can exploit these flaws to access unauthorized functionality and/or data, such as access other users' accounts, view sensitive files, modify other users' data, change access rights, etc
* Check your IAM fundamentals: Construct an access control matrix (ACM)

## **Cross-Site Scripting (XSS)**

Cross-Site Scripting (XSS) flaws occur whenever an application includes untrusted data in a new web page without proper validation or escaping, or updates an existing web page with user-supplied data using a browser API that can crete HTML or JavaScript. XSS allows attackers to execute scripts in the victim's browser which can hijack user sessions, deface web sites, or redirect the user to malicious sites.

## **Burp Suite**

Burp Suite is a popular commercial web application security tool.

* Pause HTTP requests using Burp Intercepter
* Professional Edition
* Community Edition

Developed by Portswigger.

* Portswigger Academy is a free source of labs and appsec training

## **Juice Shop**

Juice Shop is an awareness, training, demontration and exercise tool for security risks in modern web applications.

* Open-source project hosted by the non-profit Open Web Application security Project (OWASP) and is developed and maintained by volunteers
* Hidden scoreboard tracks your progress
* Book guides you towards the challenges
* Built into Web Security Dojo by requires manual launch command