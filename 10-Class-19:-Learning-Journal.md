# **Introduction**
***

[Date: 2023/05/29]

In this Class 19: Learning Journal, I am going to talk about the main ideas/concepts covered in the event-driven security lecture.

After that, I am going to make a refletion based on the question referred at the end of this page.

# **Today I Learned**
***

## **Event-Driven Security**

### **Event-Driven Architecture**

Event-Driven Architecture consist of decoupled systems that run in response to events.

* Events trigger and communicate between separate services
* Modern applications: Microservices
* Three key components: Event producers; Event routers; Event consumers

### **Event-Driven Security**

With an event-driven response system, a detective mechanism triggers a responsive mechanism to automatically remediate the event.

* Reduce detection to response time
* Raise alerts automatically
* Run code in response to events with AWS Lambda

AWS Lambda allows you to run serverless functions in response to events.

### **Serverless Code**

AWS Lambda is a compute service that runs code without the need for provisioning or managing servers (serverless).

* Code is executed on cloud compute infrastructure (no instances necessary)
* Run Lambda functions in response to events: Example, state changes in a S3 bucket; Respond to security concerns automatically 
* Alternatively, developers can build serverless applications with Lamda

### **Serverless Code**

Getting started with AWS Lambda

* AWS Lambda webpage
* AWS Lambda Developer Guide: Getting Started
* Security purposes: CloudTrail integration; CloudWatch Events integration

 "Canary in the coal mine" as a detection technique.

* Execute a Lambda function at a regular schedule interval to check the state of a resource
* Anomalies detected leat to CloudWatch alarms triggered

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/a10e6ba5-7db9-4f70-b258-72714d8821f8)

### **Threat Detection**

Amazon GuardDuty is a continuous security monitoring service that analyzes and processes the following data sources:

* VPC Flow Logs
* AWS CloudTrail management event logs
* CloudTrail S3 data event logs
* DNS logs

Comes integrated with up-to-date threat intelligence feeds from:

* AWS
* CrowdStrike
* Proofpoint
