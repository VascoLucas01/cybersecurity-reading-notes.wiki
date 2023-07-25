# **Introduction**

[Date: 2023/07/11]

In this Class 36: Learning Journal, I am going to talk about the main ideas/concepts covered in the web application security lecture.

After that, I am going to make a refletion based on the question referred at the end of this page.

# **Today I Learned**

## **Banner Grabbing**

Banner grabbing is a technique used by hacjers and security teams to gain information about a computer system on a network and services running on its open ports.

The NetCat utility is a versatile UNIX tool that can interact with TCP, UDP, or UNIX-domain sockets.

* Open TCP connections
* Send UDP packets
* Listen on arbitrary TCP and UDP ports
* Do port scanning
* Supports both IPv4 and IPv6

Invoked in Linux with nc.

## **Web Applications**

Web applications are programs allowing better communiation between businesses and their customers by way of web browser interface.

* Frontend is usually created using languages like HTML, CSS, and Javascript supported by major browsers.
* Backend uses a programming stack: LAMP, MEAN, etc.
* Unlike mobile apps, there is no specific SDK for developing web application

## **Web Application Security**

### **Careers in web application security**

Application Security Engineer.

* "The jobs and recruiting site Glassdoor puts the national average salary for an application security engineer at $98,040. That's higher than what a tech pro could earn on average as an IT security analyst ($67,056), network engineer ($73,165), or developer ($75,441)"


### **OWASP Top 10**

Open Web Application Secuirty Project (OWASP) is an international non-profit organization dedicated to web application security, most known for its list of top ten web application vulnerabilities.

The OWASP Top 10 is a regularly-updated report outlining security concerns for web application security including the 10 most critical risks.

* Extremely common in security interviews!
* Memorize and be able to explain how they work

OWASP Top 10 Web Application Security Risks (November 2021).

* 1. Broken Access Control

> Login and authentication failures

* 2. Cryptographic Failures

> Usage of non-updated cryptographic algorithms

* 3. Injection

> Injection of malicious code

* 4. Insecure Design

> Weakness in app design that compromises security

* 5. Security Misconfiguration

> Misconfiguration (in security controls) that can lead to unauthorized access 

* 6. Vulnerable and Outdated Components

> Outdated OS, etc...

* 7. Identification and Authentication Failures

> Although, the least priviledge is well-designed, here we are talking about mechanisms that deny brute force attacks, for example

* 8. Software and Data Integrity Failures

> Plugins from untruted sources that have different hashes 
 
* 9. Security Logging and Monitoring Failures

> No visibility 

* 10. Server-Side Request Forgery (SSRF)


### **Cross-Site Scripting**

Hyper Text Markup Language (HTML) is the standard markup language for creating Web pages.

"An HTTP cookie (also called web cookie, Internet cookie, browser cookie, or simply cookie) is a small piece of data stored on the user's computer by the web browser while browsing a website".

* Authentication cookies are the most common method used by web servers to know wether the user is logged in or not
* Tracking cookies, and specially third-party tracking cookies, are commonly used as ways to compile long-term records of individuals' browsing histories

Cookies come in many flavors:

* Session cookie
* Persistent cookie
* Secure cookie
* HTTP-only cookie
* Same-site cookie
* Third-party cookie
* Supercookie
* Zombie cookie


Cross-site scripting (XSS) is malicious code injection performed on client side of a web app, typically using Javascript and HTML.

* Some XSS attacks save a malicious script on the web server which can be executed in the victim's browser

The main purpose of this attack is to steal the other user's identity data - cookies, session tokens and other information.

* In most of the cases, this attack is being used to steal the other person's cookie
* Cookies help us to login automatically
* Therefore with stolen cookies, we can login with the other identities. And this is one of the reasons, why this attack is considered one of the riskiest attacks

Reflected cross-site scripting arises when an application receives data in an HTTP request and includes that data within the immediate response in an unsafe way.

### **Web Security Dojo**

"Web Security Dojo is a free open-source self-contained training environment for Web Application Security penetration testing"

For learning and practicing web app secuirty testing techniques.

Self-teaching and skill assessment in self-contained environment.

* Tools, targets, and documentation

### **DVWA**

Damn Vulnerable Web App (DVWA) is a web application deliberately designed for training purposes.

* DVWA comes preinstalled on Web Security Dojo

W3AF is a web Application Attack and Audit Framework.

* The project's goal is to create a framework to help you secure your web applications by finfing and exploiting all web application vulnerabilities
* W3AF comes preinstalled on Web Security Dojo
