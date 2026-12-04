---
title: "Blog 2"
date: 2026-12-04
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS LAMBDA WEB FUNCTIONS: RUNNING NODE.JS HTTP APPLICATIONS ON LAMBDA WITHOUT AN ADAPTER

AWS Lambda Web Functions is a new form of Lambda announced by AWS on 12/10/2026. A web app is a server listening on a port, while traditional Lambda is event-driven, so the server had to be rewritten as an event handler or wrapped with an adapter. Web Functions run the HTTP server directly on Lambda. This article summarizes the AWS documentation for readers new to serverless and has not been validated through a real deployment.

Key points to know:

* Existing servers and frameworks such as Express or Hono can be used without an adapter.
* Three concepts to remember: the Web Function holds the application, a Revision is an immutable snapshot of code and configuration, and the Endpoint is the HTTPS address that receives requests.
* Many requests share one execution environment, and Lambda scales with traffic, down to zero when idle.
* There are limitations to check first, such as cold starts after scaling to zero and endpoints that are always reachable from the internet.

It suits web apps, APIs and microservices, while event processing should stay on traditional Lambda (Event Functions). Web Functions add another way to run on Lambda rather than replacing the existing one.

## Image

![Lambda Web Functions diagram](/images/3-BlogsPosted/3.2-Blog2/lambda-web-functions.png)

## Link

* Posted in the AWS Study Group VN Facebook group on 04/12/2026, awaiting admin approval.
* [AWS News Blog - Announcing AWS Lambda Web Functions](https://aws.amazon.com/blogs/aws/announcing-aws-lambda-web-functions-for-fast-consistent-web-app-performance-anywhere/)
* [AWS Lambda Developer Guide - Web Functions](https://docs.aws.amazon.com/lambda/latest/dg/web-functions.html)

## Guide

1. Write the server as usual and make it listen on the address that Lambda provides.
2. Package the code and deploy it; Lambda creates the function and returns an HTTPS URL.
3. When requests arrive, Lambda creates execution environments and adds or removes them based on traffic.
