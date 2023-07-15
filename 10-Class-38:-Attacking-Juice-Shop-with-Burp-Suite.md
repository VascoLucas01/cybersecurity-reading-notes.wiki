# **Introduction**

# **Questions**

## **1. Explain how Burp Suite allows us to analyze web application traffic.**

Burp Suite is a popular web application security testing tool that allows security professionals to analyze the traffic between a web application and its clients. It provides a range of functionalities for assessing the security of web applications and identifying vulnerabilities.

One of the core features of Burp Suite is its proxy functionality, which allows you to intercept and modify HTTP and HTTPS requests and responses between the client and the server. By configuring your browser or application to use Burp Suite as a proxy, you can route the traffic through the tool, giving you full visibility and control over the requests and responses.

When analyzing web application traffic with Burp Suite, you can use various tools and modules within the suite to inspect, modify, and analyze different aspects of the traffic. This includes intercepting and modifying requests and responses, analyzing parameters and headers, detecting vulnerabilities, and performing automated scans.

## **2. What does the Repeater tool allow us to do with requests?**

The Repeater tool in Burp Suite allows you to manually modify and replay individual requests to the web application. It provides a dedicated interface where you can modify any part of the request, such as headers, parameters, cookies, or the request body, and then send the modified request to the server. Repeater also captures the response, allowing you to analyze it.

## **3. Why might this be a useful tool for an attacker?**

* Testing different input values
* Parameter manipulation
* Session manipulation
* Brute-forcing and fuzzing




