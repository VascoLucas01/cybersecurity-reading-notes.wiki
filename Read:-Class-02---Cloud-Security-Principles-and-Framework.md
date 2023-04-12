# **Introduction**

Cloud security principles and frameworks are essential in today's digital age to protect cloud-based systems and data from security threats and cyber-attacks. Cloud security principles provide guidelines and best pratices for data protection, identity and access management, network security, and application security. 

Cloud security frameworks provide a structured approach to implementing cloud security principles in an organization, including cloud security principles in an organization, including risk management, compliance, and governance. Adopting cloud security principles and frameworks helps organizations to protect their sensitive data and intellectual property, ensure complaince, manage risks, build trust, and minimize the impact of security incidents.

# **[Shared Responsibility Model (AWS)](https://aws.amazon.com/compliance/shared-responsibility-model/)**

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

The article discusses the importance of different compute abstraction levels in IT, as they have changed the way people consume CPU and memory resources over the past 20 years. The progression began with physical (x86) servers in the 1980s, and has since expanded to include hypervisors, containers, and functions.

The higher the level of abstraction, the more value a cloud provider can add and the more they can offload non-strategic activities from consumers. These non-strategic activities, also known as "undifferentiated heavy lifting," are tasks that AWS customers must perform but that do not necessarily differentiate them from their competitors.

To meet the diverse needs of millions of customers, AWS offers a range of flexible services that support different patterns, use cases, and requirements. AWS strives to give customers choices to enable them to achieve their goals in their respective industries.


# **[The instance (or virtual machine) abstraction](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)**

The first abstraction was introduced on AWS in 2006. Amazon Elastic Compute Cloud (Amazon EC2) is the service that enables customers to launch instances in the cloud as an IaaS. Customers are responsible for the guest operating system and above (middleware, applications, etc.) and their lifecycle, while AWS is responsible for managing the hardware and hypervisor, including their lifecycle.

At the same level of the stack, Amazon Lightsail is available, providing a simple virtual private server (VPS) solution for developers, small businesses, students, and other users who need an easy way to get started with AWS. Lightsail provides compute, storage, and networking capacity and capabilities to deploy and manage websites and web applications in the cloud.

# **[The container abstraction](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)**

The article discusses the rise of containers, a new abstraction in the IT industry that allows for the virtualization of an operating system to run separated applications with different software dependencies. Containers are implemented in two logical pieces: a containers control plane responsible for defining, deploying, and managing containers, and a containers data plane responsible for providing capacity for containers to run and connect to a network. 

Amazon launched Amazon Elastic Container Service (ECS) in 2014 and Amazon Elastic Container Service for Kubernetes (EKS) in 2017 to free AWS customers from managing a containers control plane. ECS is a highly scalable, high performance container management service that supports Docker, while EKS is based on Kubernetes. However, the containers data plane, typically a fleet of EC2 instances managed by the customer, is still not abstracted by ECS or EKS, which only abstract the control plane.

Overall, containers provide application-level virtualization. Instead of creating complex virtual machines that require their own operating systems, containers package applications and allow them to be treated as units of virtualization that become portable across operating systems and hardware platforms. Indeed, organizations implementing containerization run containerization platforms, such as Docker, that provide standanrdized interfaces to operating system resources. Also, containerization platforms share many of the same security considerations as virtualization platforms. They must enforce isolation between containers to prevent operational and security issues that might occur if an application running in one container is able to accidentally or intentionally interact with resources assigned to another container.

# **[The function abstraction](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)**

before summarizing what was addressed in the article regarding this topic, I will first talk about the main cloud service models.

### **ok**
