# **Introduction**
***
In this Class 19: Read Cloud Detective Controls I'll talk about one of the AWS services that analyze and process different data sources, Amazon GuardDuty.

# **What is Amazon GuardDuty?**
***

[Source](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

"Amazon GuardDuty is a security monitoring service that analyzes and processes [Foundational data sources](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_data-sources.html), such as AWS CloudTrail management events, AWS CloudTrail event logs, VPC flow logs (from Amazon EC2 instances), and DNS logs. It also processes [Features](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty-features-activation-model.html) such as Kubernetes audit logs, RDS login activity, S3 logs, EBS volumes, Runtime monitoring, and Lambda network activity logs. It uses threat intelligence feeds, such as lists of malicious IP addresses and domains, and machine learning to identify unexpected, potentially unauthorized, and malicious activity within your AWS environment. This can include issues like escalation of privileges, use of exposed credentials, or communication with malicious IP addresses, domains, presence of malware on your Amazon EC2 instances and container workloads, or discovery of unusual patterns of login events on your database. For example, GuardDuty can detect compromised EC2 instances and container workloads serving malware, or mining bitcoin. It also monitors AWS account access behavior for signs of compromise, such as unauthorized infrastructure deployments, like instances deployed in a Region that hasn't been used before, or unusual API calls like a password policy change to reduce password strength.

GuardDuty informs you of the status of your AWS environment by producing security [findings](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings.html) that you can view in the GuardDuty console or through [Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html). GuardDuty also provides support for you to export your findings to an Amazon Simple Storage Service (S3) bucket, and integrate with other services such as AWS Security Hub and Detective."

# **Questions**
***

## **1. What are some of the IoCs that GuardDuty can detect?**

* Malicious IP Addresses
* Malicious Domains
* Unauthorized Infrastructure Deployments
* Exposed Credentials
* Malware on EC2 Instances and Container Workloads
* Unusual Patterns of Login Events
* Escalation of Privileges

## **2. What are some of the data sources which GuardDuty can use?**

* AWS CloudTrail Management Events
* AWS CloudTrail Event Logs
* VPC Flow Logs
* DNS Logs
* Kubernetes Audit Logs
* RDS Login Activity
* S3 Logs

## **3. How does GuardDuty use access behavior to spot potential malicious activity?**

* Machine learning
* Anomaly detection
* Threat intelligence
