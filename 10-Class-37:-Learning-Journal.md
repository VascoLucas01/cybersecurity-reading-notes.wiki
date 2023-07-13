# **Introduction**

[Date: 2023/07/13]

In this Class 37: Learning Journal, I am going to talk about the main ideas/concepts covered in the AJAX and WebSocket lecture.

After that, I am going to make a refletion based on the question referred at the end of this page.

# **Today I Learned**

## **AJAX**

What is AJAX?

* AJAX, or Asynchronous JavaScript And XML, uses a combination of: A browser built-in XMLHttpRequest object (to request data from a web server); JavaScript and HTML DOM (to display or use the data)
* Key features: Read data from a web server - after a web page has loaded; Update a web page without reloading the page; send data to a web server - in the background

How does AJAX work?

1. An event occurs in a web page (the page is loaded, a button is clicked)

2. An XMLHttpRequest object is created by JavaScript

3. The XMLHttpRequest object sends a request to a web server

4. The server processes the request

5. The server sends a response back to the web page

6. The response is read by JavaScript

7. Proper action (like page update) is performed by JavaScript

## **WebSocket**

WebSocket is a computer communications protocol, providing full-duplex communication channels over a single TCP connection

* Enables interaction between web browser and web server over TCP 443 or 80
* Separate protocol from HTTP but both on layer 7, reliant on TCP at layer 4
* All popular browsers support WebSocket

## **Zed Attack Proxy**

OWASP Zed Attack Proxy (ZAP) is a web application security test tool that acts as a MITM proxy.

* Features include: Intercepting Proxy; Active and Passive Scanners; Traditional and Ajax Spiders; Brute Force Scanner; Port Scanner; Web sockets

### **Proxy Server**

Traditionally, a proxy server acts as a gateway between your PC and the internet.

* A separate computer with its own IP
* Historically, on-prem enterprises used proxies to secure traffic into and out of the company LAN

We can setup ZAP as a "proxy" to Mozilla Firefox.

Why use ZAP to perform web app security assessments?

* Automated CI/CD testing via ZAP API
* More "experimental" than the traditional go-to Burp
* Free and open source flagship active OWASP project
* No rate throttling brute force attacks; simpler to use, don't have to pass to Hydra
* Automatic scanning
* Drawbacks VS Burp: Less "mature"; Somewhat less popular

### **Exploration**

How do I use ZAP?

First, perform web app exploration procedures

* The Traditional Spider (Crawler) discovers the HTML resources (hyperlinks etc) in the web application
* The Ajax Spider works better if the application heavily relies with Ajax calls
* Proxy Regression / Unit Tests are good for security regression testing: Use if you already have a test suite or unit tests in place
* OpenAPI/SOAP Definition works if you have a well defined OpenAPI definition.

### **Performing Scans**

Next, scan for vulnerabilities.

In a passive scan, all requests proxied through ZAP or initialized by Spider are passively scanned.

* Passive scanning does not change or modify requests

Active scans are attacks against the target URL.

* View status
* View results
* Stop active scanning

Getting results.

* Security vulnerabilities are displayed as alerts.

### **Authenticated Scans**

ZAP is able to perform authenticated scans against the target.

* Form-based authentication
* Script-based authentication
* JSON-based authentication
* HTTP/NTML-based authentication

General steps

* Step 1. Define a context
* Step 2. Set the authentication mechanism
* Step 3. Define your auth parameters
* Step 4. Set relevant logged in/out indicators
* Step 5. Add a valid user and password
* Step 6. Enable forced user mode (optional)





