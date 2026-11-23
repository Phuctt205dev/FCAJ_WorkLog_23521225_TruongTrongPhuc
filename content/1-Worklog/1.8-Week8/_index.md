---
title: "Week 8 Worklog"
date: 2026-11-20
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Learn Amazon ECS Gateway from official AWS documentation.
* Share it as a Vietnamese article in the AWS Study Group VN Facebook group.
* Create an illustration diagram for the article.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Friday | - Study Amazon ECS Gateway, an AWS feature that automatically manages ingress (the entry path for external traffic) for ECS services, from the AWS launch blog and the Amazon ECS Developer Guide.<br>- Write a Vietnamese knowledge-sharing article on ECS Gateway.<br>- Draw an illustration diagram with draw.io and AWS icons.<br>- Publish the article in the AWS Study Group VN Facebook group. | 20 Nov 2026 | 20 Nov 2026 | [AWS News Blog](https://aws.amazon.com/blogs/aws/introducing-amazon-ecs-gateway-a-fully-managed-ingress-solution-for-ecs-services/); [Amazon ECS Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/gateway-overview.html); [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |

### Week 8 Achievements:

* Understood the problem ECS Gateway solves: setting up ingress separately for every ECS service is slow and leads to inconsistent configuration.
* Understood the main idea: ECS Gateway automates ingress management; the Platform team sets it up once and Application teams only connect their services.
* Understood its main limitations and when it fits, and that it is an automation layer rather than a new type of load balancer.
* Published the article in the AWS Study Group VN Facebook group together with an illustration diagram.
