---
title: "Blog 1"
date: 2026-11-20
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AMAZON ECS GATEWAY: HOW DOES AWS AUTOMATE CONTAINER INGRESS?

Amazon ECS Gateway is a feature recently announced by AWS that automatically manages ingress, the entry path for external traffic, for services running on Amazon ECS. Without it, each service needs its own load balancer, HTTPS certificate, firewall and routing rules, which is slow and easily leads to inconsistent configuration. This article summarizes the AWS documentation for readers new to containers and has not been validated through a real deployment.

Key points to know:

* ECS Gateway is an account-level resource that automatically builds and manages ingress infrastructure for ECS services.
* Responsibilities are split: the Platform team creates the Gateway and sets network and security standards once, while Application teams only add a gateway connector to their service.
* Multiple services can share the same infrastructure, and resources are cleaned up when a service is deleted.
* There are limitations to check first, such as HTTPS only and some settings that cannot be changed after creation.

It suits many web or API services where Platform and Application team responsibilities are separated. ECS Gateway is not a new type of load balancer; it is an automation layer for managing ECS ingress.

## Image

![ECS Gateway diagram](/images/3-BlogsPosted/3.1-Blog1/ecs-gateway.jpg)

## Link

* [Original post in the AWS Study Group VN Facebook group](https://www.facebook.com/photo?fbid=1687701069817331&set=gm.2343508083080817&idorvanity=660548818043427)
* [AWS News Blog - Introducing Amazon ECS Gateway](https://aws.amazon.com/blogs/aws/introducing-amazon-ecs-gateway-a-fully-managed-ingress-solution-for-ecs-services/)
* [Amazon ECS Developer Guide - Amazon ECS Gateway](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/gateway-overview.html)

## Guide

1. Prepare an ECS cluster with a service that uses the awsvpc network mode, and an IAM role that lets ECS create load balancers, certificates and security groups.
2. In the ECS console, create a Gateway with a name, the IAM role above, public or internal access, and the subnets. Check carefully because the name, access type and subnets cannot be changed after creation.
3. Associate the Gateway with the cluster that contains the service.
4. Create or update the service, add a gateway connector and name the container port that receives requests.
5. Wait until the gateway route becomes ACTIVE, then open the HTTPS address of the service to check it.
