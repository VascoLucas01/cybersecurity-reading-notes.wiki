# **Introduction**
***

All of this Class 17: Read Cloud Network Security is based on an article from IBM that can be seen [here](https://www.ibm.com/topics/vpc).

# **What is a virtual private cloud (VPC)?**
***

The article describes the concept of a Virtual Private Cloud (VPC) in detail. A VPC is a service provided by public cloud platforms that enables an enterprise to create its own private cloud environment within a shared public cloud infrastructure. This allows the enterprise to establish a virtual network that is logically isolated from other tenants in the public cloud, ensuring a private and secure space within the public cloud.

To illustrate this concept, the article uses an analogy comparing the cloud provider's infrastructure to a residential apartment building. In this analogy, being a public cloud tenant is like sharing an apartment with roommates, where resources are shared among multiple users. On the other hand, having a VPC is likened to having your own private condominium. In this case, you have exclusive access to the space, and nobody else can enter without your permission. This emphasizes the isolation and control that a VPC provides to an enterprise within the public cloud environment.

The logical isolation of a VPC is achieved through the use of virtual network functions and security features. These mechanisms allow the enterprise customer to have precise control over which IP addresses or applications can access specific resources within the VPC. The level of control is comparable to the privacy settings on social media accounts, where you can choose to share your posts with only friends or restrict them to a private audience.

# **Feature**
***

"VPCs are a “best of both worlds” approach to [cloud computing](https://www.ibm.com/topics/cloud-computing). They give customers many of the advantages of private clouds, while leveraging public cloud resources and savings. The following are some key features of the VPC model:

* **Agility.** Control the size of your virtual network and deploy cloud resources whenever your business needs them. You can scale these resources dynamically and in real-time.

* **Availability.** Redundant resources and highly fault-tolerant availability zone architectures mean your applications and workloads are highly available.

* **Security.** Because the VPC is a logically isolated network, your data and applications won’t share space or mix with those of the cloud provider’s other customers. You have full control over how resources and workloads are accessed, and by whom.

* **Affordability.** VPC customers can take advantage of the public cloud’s cost-effectiveness, such as saving on hardware costs, labor times, and other resources."

# **Benefits**
***

"Each VPC’s main features readily translate into a benefit to help your business achieve agility, increased innovation, and faster growth.

* **Flexible business growth.** Because cloud infrastructure resources—including virtual [servers](https://www.ibm.com/topics/cloud-server), [storage](https://www.ibm.com/topics/cloud-storage), and [networking](https://www.ibm.com/topics/networking)—can be deployed dynamically, VPC customers can easily adapt to changes in business needs.

* **Satisfied customers.** In today’s “always-on” digital business environments, customers expect uptime ratios of nearly 100%. The high availability of VPC environments enables reliable online experiences that build customer loyalty and increase trust in your brand.

* **Reduced risk across the entire data lifecycle.** VPCs enjoy high levels of security at the instance or subnet level, or both. This gives you peace of mind and further increases the trust of your customers.

* **More resources to channel toward business innovation.** With reduced costs and fewer demands on your internal IT team, you can focus your efforts on achieving key business goals and exercising core competencies."

# **Architecture**
***


"In a VPC, you can deploy cloud resources into your own isolated virtual network. These cloud resources—also known as logical instances—fall into three categories.

* **Compute.** Virtual server instances (VSIs, also known as virtual servers) are presented to the user as virtual CPUs (vCPUs) with a predetermined amount of computing power, memory, etc.

* **Storage.** VPC customers are typically allocated a certain [block storage](https://www.ibm.com/topics/block-storage) quota per account, with the ability to purchase more. It is akin to purchasing additional hard drive space. Recommendations for storage are based on the nature of your workload.

* **Networking.** You can deploy virtual versions of various networking functions into your virtual private cloud account to enable or restrict access to its resources. These include public gateways, which are deployed so that all or some areas of your VPC environment can be made available on the public-facing Internet; [load balancers](https://www.ibm.com/topics/load-balancing), which distribute traffic across multiple VSIs to optimize availability and performance;  and routers, which direct traffic and enable communication between network segments. Direct or dedicated links enable rapid and secure communications between your on-premises enterprise IT environment or your private cloud and your VPC resources on public cloud."

# **Three-tier architecture in a VPC**
***

"The majority of today’s applications are designed with a three-tier architecture comprised of the following interconnected tiers:

* **The web or presentation tier**, which takes requests from web browsers and presents information created by, or stored within, the other layers to end users.

* **The application tier**, which houses the business logic and is where most processing takes place.

* **The database tier**, comprised of database servers that store the data processed in the application tier.

To create a three-tier application architecture on a VPC, you assign each tier its own subnet, which will give it its own IP address range. Each layer is automatically assigned its own unique ACL.

For a more detailed explanation of how to create this architecture in a VPC and deploy applications to it, see the blog post “[Virtual Private Cloud: The Tech and the Test](https://www.ibm.com/cloud/blog/virtual-private-cloud-the-tech-and-the-test).”"

# **Security**
***

VPCs achieve high levels of security by creating [virtualized](https://www.ibm.com/topics/virtualization) replicas of the security features used to control access to resources housed in traditional data centers. These security features enable customers to define virtual networks in logically isolated parts of the public cloud and control which IP addresses have access to which resources.

Two types of network access controls comprise the layers of VPC security:

* **Access control lists (ACLs).** An ACL is a list of rules that limit who can access a particular subnet within your VPC. A subnet is a portion or subdivision of your VPC; the ACL defines the set of IP addresses or applications granted access to it.

* **Security group.** With a security group, you can create groups of resources (which may be situated in more than one subnet) and assign uniform access rules to them. For example, if you have three applications in three different subnets, and you want them all to be public Internet-facing, you can place them in the same security group. Security groups act like virtual firewalls, controlling the flow of traffic to your virtual servers, no matter which subnet they are in.

# **VPC vs. … **
***

## **VPC vs. virtual private network (VPN)**

"A virtual private network (VPN) makes a connection to the public Internet as secure as a connection to a private network by creating an encrypted tunnel through which the information travels. You can deploy a VPN-as-a-Service (VPNaaS) on your VPC to establish a secure site-to-site communication channel between your VPC and your on-premises environment or other location. Using a VPN, you can connect subnets in multiple VPCs so that they function as if they were on a single network."

## **VPC vs. private cloud**

"Private cloud and virtual private cloud are sometimes—and mistakenly—used interchangeably.  In fact, a virtual private cloud is actually a public cloud offering. A private cloud is a single-tenant cloud environment owned, operated, and managed by the enterprise, and hosted most commonly on-premises or in a dedicated space or facility. By contrast, a VPC is hosted on multi-tenant architecture, but each customer’s data and workloads are logically separate from those of all other tenants. The cloud provider is responsible for ensuring this logical isolation."

## **VPC vs. public cloud**

"A virtual private cloud is a single-tenant concept that gives you the opportunity to create a private space within the public cloud’s architecture. A VPC offers greater security than traditional multi-tenant public cloud offerings but still lets customers take advantage of the high availability, flexibility, and cost-effectiveness of the public cloud. In some cases, there may be different ways of how you scale a VPC and a public cloud account. For instance, additional storage volumes may only be available in blocks of a certain size for VPCs. Not all public cloud features are supported in all VPC offerings."


# **Questions**
***

## **1. What are some of the key features of the VPC model?**

* **Agility**

* **Availability**

* **Security**

* Affordability


## **2. What are the three tiers that comprise the three-tier architecture model?**

* **The web or presentation tier**

* **The application tier**

* **The database tier**


## **3. Describe the differences between a VPC and a VPN to someone you know from your previous job.**

"A VPC (Virtual Private Cloud) and a VPN (Virtual Private Network) are two different concepts that relate to networking and privacy. Let's break down their differences:

**Purpose:**

* VPC: A VPC is a service provided by public cloud platforms, such as Amazon Web Services (AWS) or Google Cloud Platform (GCP). Its purpose is to create a private computing environment within a shared public cloud infrastructure. It allows enterprises to have their own isolated virtual network and resources in the cloud.
* VPN: A VPN, on the other hand, is a technology used to establish a secure connection between two or more networks over the internet. It is commonly used to connect remote users or branch offices to a company's private network, ensuring encrypted communication and data privacy.

**Scope:**

* VPC: A VPC operates within a public cloud infrastructure, meaning it leverages the computing resources and services provided by the cloud provider. It allows enterprises to deploy and manage their applications and services in the cloud while maintaining control over the network configuration and security settings.
* VPN: A VPN, on the other hand, can be implemented in various scenarios, both in public and private networks. It enables secure communication between geographically dispersed networks, such as connecting remote workers to their company's internal network or connecting branch offices to a central network.

**Isolation:**

* VPC: A VPC provides logical isolation within a public cloud infrastructure. It ensures that an enterprise's virtual network is segregated from other tenants in the cloud, creating a private and secure environment.
* VPN: A VPN creates a secure and encrypted tunnel over the internet, allowing authorized users to access a private network from remote locations. It ensures that the data transmitted between the user's device and the private network remains confidential and protected from unauthorized access.

**Infrastructure Ownership:**

* VPC: In a VPC, the underlying infrastructure is owned and managed by the public cloud provider. The enterprise customer has control over their virtual network configuration and resources within the cloud provider's infrastructure.
* VPN: For a VPN, the infrastructure ownership depends on the implementation."

# **THINGS THAT I WANT TO KNOW MORE ABOUT**
***

What is a public cloud tenant?

Understand better the difference between private cloud and virtual private cloud.