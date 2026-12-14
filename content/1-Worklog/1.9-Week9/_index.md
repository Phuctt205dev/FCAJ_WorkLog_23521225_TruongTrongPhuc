---
title: "Week 9 Worklog"
date: 2026-11-26
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Learn two new AWS features from official AWS documentation, namely Lambda Metadata Endpoint and AWS Continuum.
* Write a knowledge-sharing article and draw an illustration diagram for each topic.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Tuesday | - Study AWS Lambda Metadata Endpoint, a feature that lets a Lambda function know which Availability Zone it runs in.<br>- Write a knowledge-sharing article and draw an illustration diagram on Lambda Metadata Endpoint. | 24 Nov 2026 | 24 Nov 2026 | [AWS Compute Blog](https://aws.amazon.com/blogs/compute/reducing-cross-az-latency-with-the-aws-lambda-metadata-endpoint/); [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/configuration-metadata-endpoint.html) |
| Thursday | - Study AWS Continuum for code vulnerabilities, an AWS service that finds security vulnerabilities in code and proposes fixes through pull requests.<br>- Write a knowledge-sharing article and draw an illustration diagram on AWS Continuum. | 26 Nov 2026 | 26 Nov 2026 | [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-continuum-for-code-vulnerabilities-is-now-generally-available/); [AWS Continuum User Guide](https://docs.aws.amazon.com/continuum/latest/userguide/code-vulnerabilities.html) |

### Week 9 Achievements:

* Understood that Lambda Metadata Endpoint tells a function which Availability Zone it runs in, so it can pick resources in the same zone to cut latency and cross zone data cost, while always keeping a fallback.
* Understood that AWS Continuum for code vulnerabilities checks whether a flaw can really be exploited, ranks it by its impact on the system and proposes a fix through a pull request, and every fix still needs human review.
