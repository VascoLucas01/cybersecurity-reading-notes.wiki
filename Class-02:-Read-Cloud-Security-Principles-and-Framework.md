# **Introduction**
***

Cloud security principles and frameworks are essential in today's digital age to protect cloud-based systems and data from security threats and cyber-attacks. Cloud security principles provide guidelines and best pratices for data protection, identity and access management, network security, and application security. 

Cloud security frameworks provide a structured approach to implementing cloud security principles in an organization, including cloud security principles in an organization, including risk management, compliance, and governance. Adopting cloud security principles and frameworks helps organizations to protect their sensitive data and intellectual property, ensure complaince, manage risks, build trust, and minimize the impact of security incidents.

# **[Shared Responsibility Model (AWS)](https://aws.amazon.com/compliance/shared-responsibility-model/)**
***

The responsibility for security and compliance is shared between AWS and the customer. AWS is responsible for managing the components from the host operating system to physical security, while the customer is responsible for managing the guest operating system, associated software, and AWS provided security group firewall. 

The division of responsibility is commonly referred to as Security "of" the Cloud versus Security "in" the Cloud. Customers should carefully consider the services they choose and their responsibilities based on the services used, integration into their IT environment, and applicable laws and regulations.

![imagem](https://user-images.githubusercontent.com/110473841/230940762-7b10d2e6-75f5-4efe-89b2-fd5a6c8ea688.png)

According to the shared responsibility model, AWS is responsible for the security of the infrastructure that runs all services offered in the AWS Cloud, including hardware, software, networking, and facilities. This responsibility is known as "Security of the Cloud".

The customer's security responsibility, on the other hand, is determined by AWS Cloud services they choose to use. The amount of configuration work that the customer must perform as part of their security responsibilities depends on the type of service they select. For instance, Amazon Elastic Compute Cloud (Amazon EC2), which is categorized as Infrastructure as a Service (IaaS), requires customers to perform all necessary security configuration and management tasks. In this case, customers deploying an Amazon EC2 instance are responsible for managing the guest operating system, any application software or utilities installed on the instances, and the configuration of the AWS-provided firewall, called a security group, on each instance.

For abstracted services like Amazon S3 and Amazon DynamoDB, AWS operates the infrastructure layer, the operating system, and platforms, and customers access the endpoints to store and retrieve data. In this case, customers are responsible for managing their data, including encryption options, classifying their assets, and using IAM tools to apply appropriate.

Overall, customers must carefully consider the services they choose and their associated responsibilities based on the services used, integration into their IT environment, and applicable laws and regulations. The shared responsibility model allows customers to maintain control over their deployments while relieving the operational burden.

The customer/AWS shared responsibility model also extends to IT controls, where the management, operation, and verification of IT controls are shared. AWS can help customers relieve their burden of operation controls by managing those controls associated with the physical infrastructure deployed in the AWS environment, which may have previously been managed by the customer. Customers can take advantage of shifting management of certain IT controls to AWS, resulting in a distributed control environment. Customers can then use AWS control and compliance documentation to perform their control evaluation and verification procedures as required. Examples of controls that are managed by AWS, customers, or both are provided.


**Inherited Controls.** Controls which a customer fully inherits from AWS

**Shared Controls.** Controls which apply to both the infrastructure layer and customer layers, but in completely separate contexts or perspectives. In a shared control, AWS provides the requirements for the infrastructure and the customer must provide their own control implementation within their use of AWS services.

**Customer Specific.** Controls which are solely the responsibility of the customer based on the application they are deploying within AWS services.


# **[The different abstraction levels](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)**
***

The article discusses the importance of different compute abstraction levels in IT, as they have changed the way people consume CPU and memory resources over the past 20 years. The progression began with physical (x86) servers in the 1980s, and has since expanded to include hypervisors, containers, and functions.

The higher the level of abstraction, the more value a cloud provider can add and the more they can offload non-strategic activities from consumers. These non-strategic activities, also known as "undifferentiated heavy lifting," are tasks that AWS customers must perform but that do not necessarily differentiate them from their competitors.

To meet the diverse needs of millions of customers, AWS offers a range of flexible services that support different patterns, use cases, and requirements. AWS strives to give customers choices to enable them to achieve their goals in their respective industries.


# **[The instance (or virtual machine) abstraction](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)**
***

The first abstraction was introduced on AWS in 2006. Amazon Elastic Compute Cloud (Amazon EC2) is the service that enables customers to launch instances in the cloud as an IaaS. Customers are responsible for the guest operating system and above (middleware, applications, etc.) and their lifecycle, while AWS is responsible for managing the hardware and hypervisor, including their lifecycle.

At the same level of the stack, Amazon Lightsail is available, providing a simple virtual private server (VPS) solution for developers, small businesses, students, and other users who need an easy way to get started with AWS. Lightsail provides compute, storage, and networking capacity and capabilities to deploy and manage websites and web applications in the cloud.

# **[The container abstraction](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)**
***

The article discusses the rise of containers, a new abstraction in the IT industry that allows for the virtualization of an operating system to run separated applications with different software dependencies. Containers are implemented in two logical pieces: a containers control plane responsible for defining, deploying, and managing containers, and a containers data plane responsible for providing capacity for containers to run and connect to a network. 

Amazon launched Amazon Elastic Container Service (ECS) in 2014 and Amazon Elastic Container Service for Kubernetes (EKS) in 2017 to free AWS customers from managing a containers control plane. ECS is a highly scalable, high performance container management service that supports Docker, while EKS is based on Kubernetes. However, the containers data plane, typically a fleet of EC2 instances managed by the customer, is still not abstracted by ECS or EKS, which only abstract the control plane.

Overall, containers provide application-level virtualization. Instead of creating complex virtual machines that require their own operating systems, containers package applications and allow them to be treated as units of virtualization that become portable across operating systems and hardware platforms. Indeed, organizations implementing containerization run containerization platforms, such as Docker, that provide standanrdized interfaces to operating system resources. Also, containerization platforms share many of the same security considerations as virtualization platforms. They must enforce isolation between containers to prevent operational and security issues that might occur if an application running in one container is able to accidentally or intentionally interact with resources assigned to another container.

# **[The function abstraction](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)**
***

Before summarizing what was addressed in the article regarding this topic, I will first talk about the main cloud service models.

We categorize the types of services offered by cloud service providers into several buckets based upon the nature of the offering. The wide variety of services available in the cloud are often described as "anything as a service", or the acronym XaaS, where X indicates the nature of the specific service. Although there are many different types of cloud service, we often describe them using three major service models: **infrastruture as a service (IaaS)**, **software as a service (SaaS)**, and **platform as a service (PaaS)**.

## **Infrastruture as a Service (IaaS)**

Infrastruture as a Service (IaaS) offerings allow customers to purchase and interact with the basic building blocks of a technology infrastruture. These include computing, storage, and networks. Customers have the flexibility to configure and manage those services in any way they like to meet their own business needs. The customer doesn't need to worry about the management of the underlying hardware, but they do have the ability to costumize components to meet their needs.


## **Software as a Service (SaaS)**

Software as a Service (SaaS) offerings provide customers with access to a fully managed application running in the cloud. The provider is responsible for everything from the operation of the physical datacenters to the performance management of the application itself, although some of these tasks may be outsourced to other cloud service providers. In the SaaS model, the customer is only responsible for limited configuration of the application itself, the selection of what data they wish to use with the cloud solution, and the use of application-provided access controls to limit access to that data.

## **Platform as a Service (PaaS)**

Platform as a Service (PaaS) offerings fit into the middle of SaaS and IaaS solutions. In a PaaS offering, the provider offers a platform where customers may run application that they have developed themselves. The cloud service provider builds and manages the infrastrutucture and offers customers an execution environment, which may include code libraries, services, and tools that facilitate code execution.

In addition to these 3 models, it is important so mention the function as a service (FaaS) platforms which are an example of PaaS computing. this approach allows customers to upload their own code functions to the provider and then the provider will execute those funtions on a schedule basis, in response to events, and/or on demand. The AWS Lambda service, is an example of FaaS/PaaS offering.

Because FaaS environments do not expose customers to the actual server instances executing their code, they are often referred to as serverless computing environments. However, this is somewhat of a misnomer, since FaaS environments most certainly do have servers running the code, but they do so in a manner that is transparent to the FaaS customer.

Following the author of the article, AWS Lambda is an execution environment that enables AWS customers to run a single function without managing and running a full-blown OS instance to run their code. Lambda is event-driven, allowing customers to trigger a Lambda function upon an event in another AWS service, such as an upload to Amazon S3 or a change in an Amazon DynamoDB table. Lambda's event-driven model allows customers to scale and execute their code without managing the underlying infrastructure. This abstraction layer removes the need to manage the physical hosts' status, fleet capacity, and OS patches, enabling customers to focus on their application code rather than infrastructure management.

# **[The bare metal abstraction](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)**
***

Before getting into what the author says about it, let's introduce a bit a concept of virtualization with following explanation of hypervisors and their bare metal abstration.

# **Virtualization**
***

Cloud computing providers, as well as most other modern datacenter operators, make extensive use of virtualization technology to allow multiple guest systems to share the same underlying hardware. In a virtualized datacenter, the virtual host hardware runs a special OS known as hypervisor that mediates access to the underlying hardware resources.

Virtual machines then run on top oh this virtual infrastructure provided by the hypervisor, running standard OS such as Windows and Linux variants. The virtual machines may not be aware that they are running in a virtualized environment because the hypervisor tricks them into thinking that they have normal access to the underlying hardware when, in rality, that hardware is shared with other systems.

# **Hypervisors**
***

The primary responsibility of the hypervisor is enforcing isolation between virtual machines. This means that the hypervisor must present each virtual machine with the illusion of a completely separate physical environment dedicated for use by that virtual machine.

There are two primary types of hypervisors:

* **Type I hypervisors, or bare metal hypervisors.** Operate directly on top of the underlying hardware. The hypervisor then supports guest OS for each virtual machine.

* **Type II hypervisors.** Run as an application on top of an existing OS. It is less efficient than bare metal virtualization because the host OS introduces a layer of inneficiency that consumes resources.

Returning to the author of the article,the introduction of Amazon EC2 bare metal instances, allows customers to have a direct access to hardware. This was introduced in response to customer demand for applications that require low-level hardware features and those that are intended to run directly on hardware or in non-virtualized environments. This service allows AWS users to provision bare metal instances, which provides greater flexibility compared to traditional EC2 instances.

# **[The full container abstraction (for lack of a better term)](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)**
***

The article discusses AWS Fargate, a service that provides compute capacity to AWS containers control planes. It is a production-grade service that optimizes and manages the data plane abstractions underneath the container abstraction. 

ECS has two launch types: EC2, where tasks are deployed on a customer-managed fleet of EC2 instances, and Fargate, where tasks are deployed on an AWS-managed fleet of EC2 instances. AWS Fargate allows users to get out of the undifferentiated heavy-lifting business of managing the lifecycle of that piece of infrastructure, providing a managed option for the data plane that can handle the compute unit transparently.

# **Questions**
***

## **1. Explain the levels of abstraction in AWS to someone without a technical background.**

As explained above, AWS provide different layers of abstraction, such as:

**Function.** A code-based abstraction layer where a user can simply upload their code to AWS and the service takes care of running it as a function without the user having to worry about the underlying infrastructure. Example: AWS Lambda

**Container.** A lightweight virtualization technology that allows a user to package their application and its dependencies into a single unit that can be deployed and run consistently across different environments. Example: Amazon Elastic Container Service (ECS)

**VM.** A virtualization technology that allows multiple virtual machines to run on a single physical server, each with its own operating system and software stack.

**Physical Server.** The most basic layer of abstraction where the user has direct access to the physical hardware resources.

Having different levels of abstraction is important for users without a technical background as it allows them to focus on their applications and business needs without worrying about the underlying infrastructure. It also allows them to choose in which layer of abstration the company's needs best suits.

## **2. What are the control plane and data plane responsible for in container abstraction? [Source](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)**

**Control Plane:** "is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers."

**Data Plane:** "is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network."

## **3. Where does AWS Lambda fall in the layers of abstraction and what makes it so special?  [Source](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)**

AWS Lambda falls under the "function" layer. "Lambda is an execution environment that allows an AWS customer to run a single function. So instead of having to manage and run a full-blown OS instance to run your code, or having to track all software dependencies in a user-built container to run your code, Lambda allows you to upload your code and let AWS figure out how to run it at scale." 