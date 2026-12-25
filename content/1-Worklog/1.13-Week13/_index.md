---
title: "Week 13 Worklog"
date: 2026-12-25
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

### Week 13 Objectives:

* Identify what the project still lacks compared with the workshop requirements.
* Fix the gaps in the alarms built earlier.
* Measure again the load that the version running on AWS can handle.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Thursday | - Compare the project with the workshop requirements of the program to identify the missing parts.<br>- Review the two existing alarms and how Lambda and API Gateway record errors to find missed cases. | 24 Dec 2026 | 24 Dec 2026 | [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html); [API Gateway Metrics](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-metrics.html) |
| Friday | - Measure the load on AWS again for reading events, booking with enough seats and competing for the last ticket.<br>- Add two alarms for API errors and overload, and send all alarms by email.<br>- Limit the API on AWS to accept write requests only from the project website.<br>- Fix the false clean result of the resource check tool and write a guide for deploying from scratch. | 25 Dec 2026 | 25 Dec 2026 | [API Gateway CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html); [Amazon SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html); [Grafana k6](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/ramping-vus/) |

### Week 13 Achievements:

* Understood that the Lambda error metric does not count errors handled by the application or requests rejected because of overload, so the first two alarms missed these cases.
* Extended to four alarms that send email and checked the notification path, while automatic detection of a real overload has not been tested.
* Understood that the website and the API share one domain through CloudFront, so CORS does not need to be open and the API can reject write requests from unknown origins.
* Measured again that reading stays stable with 100 users, while booking passes with 20 users in small groups and does not pass with 100 users, although ticket and seat counts stay correct.
