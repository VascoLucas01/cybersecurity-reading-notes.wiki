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





# **Reflection**
***