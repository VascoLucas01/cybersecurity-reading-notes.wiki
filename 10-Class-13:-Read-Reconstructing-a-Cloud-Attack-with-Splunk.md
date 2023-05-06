# **Introduction**
***

Many people have different opinions on what a proxy is:

* Security Professionals jump to HTTP Proxies (BurpSuite) or pivoting with a SOCKS/SSH Proxy (Chisel, ptunnel, sshuttle).

* Web Developers use proxies like Cloudflare or ModSecurity to block malicious traffic.

* Average people may think a proxy is used to obfuscate your location and access another country's Netflix catalog.

* Law Enforcement often attributes proxies to illegal activity.

So, let's dive deeper into what is a forward and reverse proxies.

**Source:** Introduction to Network, Hack the Box Academy

# **What is a reverse proxy?**
***

A reverse proxy is a type of server that is positioned in front of web servers and receives client requests, such as from a web browser, which it then forwards to the web servers. The main purpose of a reverse proxy is to improve security, performance, and reliability of web services. To better understand how reverse proxies work and the benefits they provide, it's important to first define proxy servers in general.

# **What is a proxy server?**
***

A forward proxy, also known as a proxy server or web proxy, is a server that stands between a group of client machines and the internet. It intercepts client requests for sites and services and communicates with web servers on their behalf. This allows the clients to access content on the internet without revealing their IP address or other identifying information to the websites they are visiting. Forward proxies can also be used to cache web content, improve performance by reducing the amount of data transmitted, and provide access control and security features.

There are a few reasons one might want to use a forward proxy:

* **To avoid state or institutional browsing restrictions** - Some governments, schools, and other organizations use firewalls to give their users access to a limited version of the Internet. A forward proxy can be used to get around these restrictions, as they let the user connect to the proxy rather than directly to the sites they are visiting.

* **To block access to certain content** - Conversely, proxies can also be set up to block a group of users from accessing certain sites. For example, a school network might be configured to connect to the web through a proxy which enables content filtering rules, refusing to forward responses from Facebook and other social media sites.

* **To protect their identity online** - In some cases, regular Internet users simply desire increased anonymity online, but in other cases, Internet users live in places where the government can impose serious consequences to political dissidents. Criticizing the government in a web forum or on social media can lead to fines or imprisonment for these users. If one of these dissidents uses a forward proxy to connect to a website where they post politically sensitive comments, the [IP address](https://www.cloudflare.com/learning/dns/glossary/what-is-my-ip-address/) used to post the comments will be harder to trace back to the dissident. Only the IP address of the proxy server will be visible.

[Source](https://www.cloudflare.com/learning/cdn/glossary/reverse-proxy/)

# **How is a reverse proxy different?**
***

A reverse proxy server intercepts requests from clients and sits in front of one or more web servers. It sends requests to and receives responses from the origin server of a website, instead of clients communicating directly with the origin server. The difference between a forward and reverse proxy is that a forward proxy sits in front of a client and ensures no origin server ever communicates directly with that client, while a reverse proxy sits in front of an origin server and ensures no client ever communicates directly with that origin server.

Below we outline some of the benefits of a reverse proxy:

* **[Load balancing](https://www.cloudflare.com/learning/cdn/cdn-load-balance-reliability/)** - A popular website that gets millions of users every day may not be able to handle all of its incoming site traffic with a single origin server. Instead, the site can be distributed among a pool of different servers, all handling requests for the same site. In this case, a reverse proxy can provide a load balancing solution which will distribute the incoming traffic evenly among the different servers to prevent any single server from becoming overloaded. In the event that a server fails completely, other servers can step up to handle the traffic.
* **Protection from attacks** - With a reverse proxy in place, a web site or service never needs to reveal the IP address of their origin server(s). This makes it much harder for attackers to leverage a targeted attack against them, such as a [DDoS attack](https://www.cloudflare.com/learning/ddos/what-is-a-ddos-attack/). Instead the attackers will only be able to target the reverse proxy, such as Cloudflare’s [CDN](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/), which will have tighter security and more resources to fend off a cyber attack.
* **[Global server load balancing](https://www.cloudflare.com/learning/cdn/glossary/global-server-load-balancing-gslb/) (GSLB)** - In this form of load balancing, a website can be distributed on several servers around the globe and the reverse proxy will send clients to the server that’s geographically closest to them. This decreases the distances that requests and responses need to travel, minimizing load times.
* **Caching** - A reverse proxy can also [cache](https://www.cloudflare.com/learning/cdn/what-is-caching/) content, resulting in faster performance. For example, if a user in Paris visits a reverse-proxied website with web servers in Los Angeles, the user might actually connect to a local reverse proxy server in Paris, which will then have to communicate with an origin server in L.A. The proxy server can then cache (or temporarily save) the response data. Subsequent Parisian users who browse the site will then get the locally cached version from the Parisian reverse proxy server, resulting in much faster performance.
* **SSL encryption** - [Encrypting](https://www.cloudflare.com/learning/ssl/what-is-encryption/) and decrypting [SSL](https://www.cloudflare.com/learning/security/glossary/what-is-ssl/) (or [TLS](https://www.cloudflare.com/learning/security/glossary/transport-layer-security-tls/)) communications for each client can be computationally expensive for an origin server. A reverse proxy can be configured to decrypt all incoming requests and encrypt all outgoing responses, freeing up valuable resources on the origin server.

# **Questions**
***

## **1. What are the benefits of a forward proxy?**

* Security
* Anonymity
* Caching

## **2. Explain the differences between a forward and a reverse proxy?**

A forward proxy sits in front of a group of client machines, intercepting and filtering requests made by those clients to the Internet. The proxy server communicates with web servers on behalf of those clients, like a middleman. 

A reverse proxy, on the other hand, sits in front of one or more web servers, intercepting requests from clients. When clients send requests to the origin server of a website, those requests are intercepted at the network edge by the reverse proxy server. The reverse proxy server will then send requests to and receive responses from the origin server. 

## **3. Explain to your manager why your organization might benefit from implementing a reverse proxy?**

Implementing a reverse proxy can bring several benefits to an organization. 

* It can improve security by filtering and blocking incoming traffic, preventing direct communication between clients and servers, and providing a secure entry point to internal web applications. 
* It can be used for load balancing, distributing incoming traffic evenly among multiple web servers, improving performance and reliability. 
* It can cache frequently accessed content, reducing bandwidth usage and speeding up access to frequently accessed websites. 

In fact, implementing a reverse proxy can improve security, reliability, and performance, making it a valuable addition to any organization's network infrastructure.






