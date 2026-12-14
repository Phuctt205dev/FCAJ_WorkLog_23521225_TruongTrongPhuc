---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “Cloud Mastery x FCAJ: CloudOps”

### Event Objectives

- Provide a big picture of CloudOps in large enterprises
- Share real experience in operating, connecting and keeping systems resilient on AWS
- Connect the FCAJ community and fellow students
- Close the Cloud Mastery series between FPT University and FCAJ

### Speakers

- **Duy Khanh** – NAB
- **Phuc Khang** – FCAJ Member
- **Le Luc** – LPC Co., Ltd
- **Duy Khiem** – Styl Solutions
- **Do Hoang Hieu** – LPC Co., Ltd

### Key Highlights

#### From Secure Code to Safe Release

- **Shift-Left Security**: Integrate vulnerability scanning (Snyk) right when code is written
- **Release strategies**: Rolling, Blue/Green and Canary
- **Feature Flag**: Combined with the strategies above to deliver new features smoothly with no downtime

#### Build, Heal, Break: Autonomous Cloud Operations on AWS

- **Bottleneck**: The CloudOps team is overloaded by manual requests
- **Build**: Self-service platform (Backstage) and a temporary environment for each Pull Request
- **Break**: Controlled Chaos Engineering on AWS FIS
- **Heal**: Closed self-healing loop towards Agentic Ops

#### VPC Peering & Transit Gateway

- **Context**: Strict multi-account separation in banking
- **Choosing the connection**: Direct VPC Peering or Transit Gateway
- **Combination**: Inspection VPC and Hybrid Cloud (VPN/Direct Connect) to optimize both security and operating cost

#### Collapse or Survive: When an Availability Zone fails

- **Problem**: Multi-AZ architectures that are right in theory still fail in practice
- **Gray Failure**: The failure that hides behind healthy signals
- **Metrics and principles**: RTO/RPO/SLO and Static Stability
- **Response**: ARC Zonal Shift

### Key Takeaways

#### Operations Mindset

- **Shift-Left Security**: A flaw fixed while code is being written costs less than one found at release, and scanning at that stage turns security from a final gate into a continuous step
- **Release strategies and Feature Flag**: Each strategy balances rollback speed, cost and blast radius. Blue/Green rolls back fastest but needs a duplicate environment, Rolling is cheapest but slow to undo, and Canary exposes only a few users first. A Feature Flag separates deploying from enabling, so a faulty feature can be turned off without redeploying
- **Build, Break, Heal**: Manual requests are the bottleneck. A self-service platform and a temporary environment per Pull Request remove the waiting, Chaos Engineering finds weaknesses under control before users do, and a self-healing loop reduces human handling

#### Technical Architecture

- **VPC Peering and Transit Gateway**: Peering is a direct, cheap and simple link but does not forward traffic through a third VPC, so every pair needs its own connection. Transit Gateway is one hub for many VPCs and also connects VPN and Direct Connect
- **Multi-account separation**: Strict separation multiplies the number of connections, which is why one central hub is easier to manage than many separate links
- **Inspection VPC and Hybrid Cloud**: Traffic between networks passes through one central inspection point, and hybrid links must balance security against operating cost

#### Resilience Strategy

- **Gray Failure**: A component reports healthy while users still hit errors, which explains why a Multi-AZ design that is right in theory can still collapse, so observation from the user point of view is needed
- **Static Stability**: When one Availability Zone fails, the system keeps running without creating new resources during the incident. The trade-off is keeping spare capacity ready in each zone
- **ARC Zonal Shift**: Moves traffic away from the impaired Availability Zone to healthy ones for a fast response
- **RTO, RPO and SLO**: RTO is the maximum downtime, RPO is the maximum data loss and SLO is a measurable service target. Lower targets cost more, so they show whether a design is enough for its purpose

### Applying to Work

- **Scan security at the coding stage**: Bring vulnerability scanning into writing code and pull requests instead of waiting until release
- **Choose the release strategy by risk**: Use Canary or Blue/Green for large changes and combine with a Feature Flag to switch features on and off
- **Reduce manual work and test failure on purpose**: Use a temporary environment per Pull Request, and upgrade the load testing already done for the event registration project into controlled fault tests
- **Choose the network connection by scale**: VPC Peering for a few VPCs, Transit Gateway when many VPCs or accounts connect, and an Inspection VPC when traffic must be checked
- **Design for Availability Zone failure**: Treat Multi-AZ as not enough, set RTO, RPO and SLO for each function, prepare Static Stability and know how to use ARC Zonal Shift

### Event Experience

Attendance at the **“Cloud Mastery x FCAJ: CloudOps”** workshop, held on the morning of 12/12/2026 on the 26th floor of Bitexco Financial Tower, as an attendee. Key experiences included:

#### Learning from real systems
- Content came from real enterprise operations, from strict multi-account separation in banking to the failure of a whole Availability Zone.

#### A full CloudOps cycle
- The four topics followed one line, from security when writing code and safe release, through automated operations and network connection, to resilience when a zone fails.

#### Team game
- The workshop closed with the **“Đồng lòng diệt boss”** game on a platform developed by the FCAJ team, with nearly 200 students answering questions together.

#### Some event photos
![Group photo at Cloud Mastery x FCAJ: CloudOps](/images/4-EventParticipated/4.3-Event3/event-3-group.jpg)

![Photo at Cloud Mastery x FCAJ: CloudOps](/images/4-EventParticipated/4.3-Event3/event-3-talk.jpg)

> Overall, the workshop gave a full view of the CloudOps cycle, from secure code and safe release to operations and resilience.
