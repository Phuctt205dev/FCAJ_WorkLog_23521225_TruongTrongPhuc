---
title: "Week 7 Worklog"
date: 2026-11-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Check the application and infrastructure configuration after the trial deployment.
* Add tools for monitoring and testing the application on AWS.
* Evaluate responsiveness and booking accuracy when multiple users access the application.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Wednesday | - Check backend functionality in the local environment.<br>- Check the format and validity of the Terraform configuration. | 11 Nov 2026 | 11 Nov 2026 | [Python unittest](https://docs.python.org/3/library/unittest.html); [Terraform](https://developer.hashicorp.com/terraform/cli/run) |
| Friday | - Build and deploy a CloudWatch dashboard and alarms for errors and response time.<br>- Update the testing tool to connect to the application on AWS, prepare test data, and display results.<br>- Test reading data and booking tickets with different numbers of users; compare results with application data and monitoring metrics. | 13 Nov 2026 | 13 Nov 2026 | [CloudWatch Dashboard](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html); [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html); [Lambda monitoring](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html); [Grafana k6](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/ramping-vus/) |

### Week 7 Achievements:

* Passed 63 local backend tests; 12 integration tests were not run. The Terraform configuration passed formatting and validation checks.
* Built a CloudWatch dashboard and two alarms for errors and response time; metrics were observed while testing registration and login.
* Updated the testing tool to work with the application on AWS, prepare test users and events, monitor progress, and check data after each run.
* Successfully tested reading data with 100 concurrent users. The 500-user test did not pass because some requests failed when the system reached its processing limit.
* Tested booking with small groups and checked ticket and remaining seat counts. Some runs with more people competing for tickets encountered technical errors even though the data checks passed.
* Identified the Lambda concurrency limit of 10 and used monitoring results to investigate errors observed during load testing.
