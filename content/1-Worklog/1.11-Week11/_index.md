---
title: "Week 11 Worklog"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Learn three new AWS features from official AWS documentation, namely Lambda Metadata Endpoint, AWS Continuum and IAM Role Manager.
* Write a knowledge-sharing article and draw an illustration diagram for each topic.
* Attend the CloudOps workshop to learn how enterprises operate systems.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Friday | - Study AWS Lambda Metadata Endpoint, a feature that lets a Lambda function know which Availability Zone it runs in.<br>- Write a knowledge-sharing article and draw an illustration diagram on Lambda Metadata Endpoint. | 11 Dec 2026 | 11 Dec 2026 | [AWS Compute Blog](https://aws.amazon.com/blogs/compute/reducing-cross-az-latency-with-the-aws-lambda-metadata-endpoint/); [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/configuration-metadata-endpoint.html) |
| Friday | - Study AWS Continuum for code vulnerabilities, an AWS service that finds security vulnerabilities in code and proposes fixes through pull requests.<br>- Write a knowledge-sharing article and draw an illustration diagram on AWS Continuum. | 11 Dec 2026 | 11 Dec 2026 | [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-continuum-for-code-vulnerabilities-is-now-generally-available/); [AWS Continuum User Guide](https://docs.aws.amazon.com/continuum/latest/userguide/code-vulnerabilities.html) |
| Saturday | - Attend the Cloud Mastery x FCAJ CloudOps workshop on secure code and safe release, autonomous cloud operations, VPC connectivity and Availability Zone failures. | 12 Dec 2026 | 12 Dec 2026 | |
| Sunday | - Study AWS IAM Role Manager, a feature that automatically creates the IAM roles AWS services need.<br>- Write a knowledge-sharing article and draw an illustration diagram on IAM Role Manager. | 13 Dec 2026 | 13 Dec 2026 | [AWS Security Blog](https://aws.amazon.com/blogs/security/how-aws-iam-role-manager-rethinks-the-starting-point-for-iam-roles/); [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_role-manager.html) |

### Week 11 Achievements:

* Understood that Lambda Metadata Endpoint tells a function which Availability Zone it runs in, so it can pick resources in the same zone to cut latency and cross zone data cost, while always keeping a fallback.
* Understood that AWS Continuum for code vulnerabilities checks whether a flaw can really be exploited, ranks it by its impact on the system and proposes a fix through a pull request, and every fix still needs human review.
* Understood that IAM Role Manager creates or reuses the IAM role a service needs when a resource is created, but the starting role can be broad, so permissions still have to be narrowed.
* Understood from the CloudOps workshop that each technique, such as early security scanning, Canary release, controlled fault testing or Static Stability, answers one specific risk in the operations cycle and carries a trade-off in cost or complexity.
* Completed three knowledge-sharing articles with illustration diagrams.
