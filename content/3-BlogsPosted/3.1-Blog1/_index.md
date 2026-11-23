---
title: "Blog 1"
date: 2026-11-20
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AMAZON ECS GATEWAY: HOW DOES AWS AUTOMATE CONTAINER INGRESS?

Amazon ECS Gateway is a feature announced by AWS on 20/10/2026 that automatically manages ingress, the entry path for external traffic, for services running on Amazon ECS. Without it, each service needs its own load balancer, HTTPS certificate, firewall and routing rules, which is slow and easily leads to inconsistent configuration. This article summarizes the AWS documentation for readers new to containers and has not been validated through a real deployment.

Key points to know:

* ECS Gateway is an account-level resource that automatically builds and manages ingress infrastructure for ECS services.
* Responsibilities are split: the Platform team creates the Gateway and sets network and security standards once, while Application teams only add a gateway connector to their service.
* Multiple services can share the same infrastructure, and resources are cleaned up when a service is deleted.
* There are limitations to check first, such as HTTPS only and some settings that cannot be changed after creation.

It suits many web or API services where Platform and Application team responsibilities are separated. ECS Gateway is not a new type of load balancer; it is an automation layer for managing ECS ingress.

## Image

![ECS Gateway diagram](/images/3-BlogsPosted/3.1-Blog1/ecs-gateway.jpg)

## Link

* [Original post in the AWS Study Group VN Facebook group](https://www.facebook.com/photo?fbid=1687701069817331&set=gm.2343508083080817&idorvanity=660548818043427) (posted on 20/11/2026)
* [AWS News Blog - Introducing Amazon ECS Gateway](https://aws.amazon.com/blogs/aws/introducing-amazon-ecs-gateway-a-fully-managed-ingress-solution-for-ecs-services/)
* [Amazon ECS Developer Guide - Amazon ECS Gateway](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/gateway-overview.html)

## Guide

1. The Platform team creates a Gateway and chooses the network and security settings.
2. The Gateway is associated with one or more ECS clusters.
3. Each service adds a gateway connector; ECS then builds the load balancer, certificate and routing, and gives the service its own HTTPS address.
