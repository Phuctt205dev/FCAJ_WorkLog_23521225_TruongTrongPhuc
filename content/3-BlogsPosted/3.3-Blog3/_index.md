---
title: "Blog 3"
date: 2026-12-13
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AWS IAM ROLE MANAGER: AUTOMATICALLY CREATING IAM ROLES FOR AWS SERVICES AND WHAT TO WATCH FOR

AWS IAM Role Manager is a capability in AWS Identity and Access Management (IAM) that automatically sets up the IAM roles AWS services need, recently made generally available. Many services act on the user's behalf and need an IAM role, and users used to write the trust policy, choose permissions and attach them by hand. This article summarizes the AWS documentation for readers new to IAM and has not been validated through a real deployment.

Key points to know:

* Role manager is an optional account-level setting: when a resource is created in the console of a supported service, it creates a default role or reuses an existing one that already has the needed permissions.
* Roles come from AWS-managed role templates and are still ordinary IAM roles that can be viewed, edited and deleted.
* The starting role can be broader than needed, for example Lambda's role carries PowerUserAccess, so permissions should be narrowed later; AWS recommends keeping role manager on in development accounts and turning it off in production.
* There are limitations to check first, such as working only in the consoles of supported services, and a role that is edited leaves role manager's management.

It suits getting started quickly or working in a development account. Role manager does not replace careful permission design; it moves the role-creation step to AWS, and narrowing permissions remains the user's job.

## Image

![IAM Role Manager diagram](/images/3-BlogsPosted/3.3-Blog3/aws-iam-role-manager.png)

## Link

* [Original post in the AWS Study Group VN Facebook group](https://www.facebook.com/photo?fbid=1714617953792309&set=gm.2370311737067118&idorvanity=660548818043427)
* [AWS What's New - AWS IAM now provides role manager](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-iam-role-manager/)
* [AWS Security Blog - How AWS IAM role manager rethinks the starting point for IAM roles](https://aws.amazon.com/blogs/security/how-aws-iam-role-manager-rethinks-the-starting-point-for-iam-roles/)
* [IAM User Guide - Create roles automatically with role manager](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_role-manager.html)

## Guide

1. Use a development or test account and sign in as a user who can change the IAM settings of the account.
2. Open the IAM console, go to Account settings, find the role manager section and choose Enable.
3. Open the Lambda console and create a new function, keeping the default role that role manager provides.
4. Open the new role in the IAM console to review its trust policy, permissions and source role template. The AcquireRole event in CloudTrail shows when the role was created.
5. Narrow the role down to the permissions the function needs, then run the function again to check that it still works.
