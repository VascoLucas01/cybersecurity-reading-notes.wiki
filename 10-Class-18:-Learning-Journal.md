# **Introduction**
***

# **Today I Learned**
***

## **API**

"An application programming interface (API) is an interface that defines interactions between multiple software applications or mixed hardware-software intermediaries."

### **REST API**

Representational State Transfer (REST) API is a type of modern architectural style of API facilitating machine to machine communication.

* Formats: JSON, XML, or HTML
* Pass in a noun and a verb
* Uses HTTP methods: GET to fetch data; PUT to alter the state of data (such as an object, file or block)

## **Cloud Logging and Monitoring**

### **[AWS CloudTrail](https://aws.amazon.com/pt/cloudtrail/)**

AWS CloudTrail is a service that enables governance, compliance, operational auditing, and risk auditing of your AWS account (It collects data to be further analyzed; gives visibility, accounting).

Each CloudTrail log includes the following parameters:

* The service
* The name of API action performed
* Region resource located in
* Response elements
* Principal (entity responsible for a specific request) that made the request
* Date and time of the request
* IP address

Who made the request? What services are being used? etc.. everything that it is going on in the infrastructure.

It is possible to configure CloudTrail to save the logs to a S3 bucket. After storing those logs it is possible to take actions.

CloudTrail logs perform the following:

* Maintains event history of account activity, including CLI
* Important part of AWS cloud threat detection: 1. Pricing ("You can view, filter, and download the most recent 90 days of your account activity for all management events in supported AWS services free of charge."
* What types of events are handled by AWS CloudTrail? API vs Non-API; Management vs Data Events

### **[CloudWatch](https://aws.amazon.com/pt/cloudwatch/)**

Amazon CloudWatch is a monitoring and obervability service built for DevOps engineers, developers, site reliability engineers (SREs), and IT managers.

Key functions include:

* Infrastructure monitoring and troubleshooting
* Resource optimization
* Application monitoring
* Log analytics

Amazon CloudWatch enables you to set alarms and automate actions based on either predefined thresholds, or on machine learning algorithms that identify anomalous behavior in your metrics.

Key components include:

* Alarms
* Dashboards
* Logs

CloudWatch Logs is a log aggregation service that supports ingestion of both AWS and non-AWS sources.

* Route 53 DNS query logs
* VPC flow logs (store ingress and egress traffic)

Logs from the same source are organized into a single log stream.

Retention can be as short as 1 day or as long as 10 years.

Archivable to S3 bucket.

* Metric filters
* Events

### **VPC Flow Logs**

VPC Flow Logs is a feature that enables you capture information about the IP traffic going to and from network interfaces in your VPC.

Flow log data can be published to Amazon CloudWatch Logs or Amazon S3.

After you've created a flow log, you can retrieve and view its data in the chosen destination.



# **Reflection**
***