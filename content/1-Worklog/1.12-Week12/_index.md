---
title: "Week 12 Worklog"
date: 2026-12-18
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Review the AWS services of the project after the deployment and testing stage.
* Clarify why each service fits the role it currently has.
* Review the project architecture and ticket booking flow through diagrams.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Thursday | - Compare the operation and pricing of EC2 in the initial architecture with Lambda in the current one.<br>- Review how S3 and CloudFront work together to store and deliver the website interface.<br>- Review the role of DynamoDB in data storage and of CloudWatch in monitoring. | 17 Dec 2026 | 17 Dec 2026 | [Amazon EC2](https://aws.amazon.com/ec2/); [AWS Lambda](https://aws.amazon.com/lambda/); [Amazon S3](https://aws.amazon.com/s3/); [Amazon CloudFront](https://aws.amazon.com/cloudfront/); [Amazon DynamoDB](https://aws.amazon.com/dynamodb/); [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/) |
| Friday | - Draw the project architecture diagram based on the current Terraform configuration, showing the role of each service.<br>- Check the booking source code and draw the processing flow of a single booking. | 18 Dec 2026 | 18 Dec 2026 | [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |

### Week 12 Achievements:

* Understood that EC2 charges for server running time while Lambda charges only when work is processed, so Lambda fits better for an event registration website with uneven traffic.
* Understood that S3 only keeps the interface files, while CloudFront is the single access address that lets the website use HTTPS and load faster.
* Understood that DynamoDB needs no server management, so it works with Lambda without adding infrastructure to operate.
* Understood that CloudWatch does not serve users directly but shows how the other services are running.
* Understood the processing order of a booking, from recognizing a repeated request and checking existing tickets and remaining seats to writing the data.
