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


