---
title: "Blog 2"
date: 2026-12-11
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS LAMBDA METADATA ENDPOINT: REDUCING LATENCY WHEN LAMBDA ACCESSES RESOURCES ACROSS AVAILABILITY ZONES

AWS Lambda Metadata Endpoint is a recently announced feature that lets a Lambda function know which Availability Zone (AZ) it runs in. Lambda spreads execution environments across several AZs, but functions previously could not tell where they were, so they often called resources in another AZ, which adds latency and data transfer cost. This article summarizes the AWS documentation for readers new to serverless and has not been validated through a real deployment.

Key points to know:

* The metadata endpoint is a local HTTP API inside the Lambda execution environment that returns the AZ ID of the function, for example use1-az1.
* Comparisons should use the AZ ID instead of the AZ name, because an AZ ID always points to the same physical location in every AWS account.
* With the AZ ID, a function can pick resources in the same AZ to reduce latency and data transfer cost, and the feature has no extra charge.
* There are points to watch for, such as always keeping a fallback when no resource is in the same AZ, and reading the AZ ID again after a SnapStart restore.

It suits functions that make many calls to services with a separate address in each AZ, such as ElastiCache or RDS read replicas. The metadata endpoint does not change how Lambda runs; it adds one missing piece of information, which AZ the function is in.

## Image

![Lambda Metadata Endpoint diagram](/images/3-BlogsPosted/3.2-Blog2/lambda-metadata-endpoint.png)

## Link

* [Original post in the AWS Study Group VN Facebook group](https://www.facebook.com/photo?fbid=1723250879595683&set=gm.2378887396209552&idorvanity=660548818043427)
* [AWS What's New - AWS Lambda now supports Availability Zone metadata](https://aws.amazon.com/about-aws/whats-new/2026/03/lambda-availability-zone-metadata/)
* [AWS Compute Blog - Reducing cross-AZ latency with the AWS Lambda metadata endpoint](https://aws.amazon.com/blogs/compute/reducing-cross-az-latency-with-the-aws-lambda-metadata-endpoint/)
* [AWS Lambda Developer Guide - Using the Lambda metadata endpoint](https://docs.aws.amazon.com/lambda/latest/dg/configuration-metadata-endpoint.html)

## Guide

1. Prepare a Lambda function and a resource with copies in several AZs, such as ElastiCache, then note the AZ ID and address of each copy.
2. Add the Powertools for AWS Lambda library to the function. It is available for Python, TypeScript, Java and .NET.
3. Use the Powertools metadata utility to get the AZ ID of the function. The library keeps the result for later calls.
4. Compare this AZ ID with the list from step 1 to pick the copy in the same AZ, and set a fallback copy for when none matches.
5. Write the AZ ID and the chosen address to the log, then run the function a few times to check that it picks correctly.
