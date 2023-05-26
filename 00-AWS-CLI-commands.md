* aws configure
* aws s3 mb s3://<BUCKET_NAME> --region  (mb -> make bucket)

> **mb:** make bucket

> The <BUCKET_NAME> should be unique

* aws s3 ls 
* aws s3 cp file s3://<BUCKET_NAME>
* aws iam create-user --user-name <USER_NAME>
* aws iam create-group --group-name <GROUP_NAME>
* aws iam list-groups
* aws iam attach-group-policy --policy-arn <ARN>
* [Create VPC](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpc.html)
* [Create subnet](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-subnet.html)
* [Modify subnet attributes](https://docs.aws.amazon.com/cli/latest/reference/ec2/modify-subnet-attribute.html)
* [Create Internet Gateway](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-internet-gateway.html)
* [Attach Internet Gateway](https://docs.aws.amazon.com/cli/latest/reference/ec2/attach-internet-gateway.html)



