---
title: "Event 2"
date: 2026-10-24
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: “First Cloud AI Journey Meet Up”

### Event Objectives

- Hear Tech Leads and engineers from companies share about Cloud and AI Agents on AWS
- Network with the community and fellow students

### Speakers

- **Kiet Tran** – Revve AI
- **Long Huynh** – Styl Solution
- **Thinh Nguyen** – Styl Solution
- **Xuan An** – Leader, AWS Student Builder Group HCMUTE
- **Khoa Kieu** – Tech Lead, ACB
- **Nghi Danh** – AWS Community Builder

### Key Highlights

#### Hear, Think, Speak: Building a Vietnamese voice-AI contact center on AWS

- **Architecture**: Voice AI architecture that reduces latency to ~1.8s for smooth conversations
- **Live demo**: An AI calls directly to run a preliminary interview for a Cloud Engineer position in Vietnamese

#### AWS Resource Access Manager

- **Resource sharing**: Safely between accounts in an AWS Organization
- **Benefits**: Saves cost and consolidates network administration
- **Permission control**: IAM policies combined with SCPs so that no one exceeds the permission ceiling

#### AWS Pentest with AWS Continuum / Security Agent

- **Early assessment**: Terraform code review, attached directly to GitLab/GitHub PRs to catch errors
- **Automated pentest**: Security Agent acts as a real user in SIT/UAT environments before real deployment

#### Amazon Bedrock AgentCore

- **Agent Runtime**: MicroVMs running on EC2 Spot, very economical
- **Memory**: Short-term (synchronous) and long-term (asynchronous) layers so the Agent understands the user context deeply

#### Kiro Crew

- **AI Agents running 24/7**: Support code review and system checks
- **Artifacts**: Scrape real job data and build charts right inside the chat
- **Context Window**: Auto Compact when context reaches 70-90%, and Break down context to see the tokens used by each component
- **Memory and Guardrails**: Clean old memory to avoid cost bloat, and a security layer that stops AI from deleting infrastructure or leaking secrets and credentials

### Key Takeaways

#### AI in Real Projects

- **Voice AI latency**: Latency is the sum of speech recognition, the model, speech synthesis and the network, and about 2s is the limit for a smooth conversation. Stages should overlap through streaming instead of waiting for a full sentence, and the slowest cases should be measured, not only the average
- **AgentCore Runtime and Memory**: Each conversation runs in its own MicroVM, which keeps conversations isolated and is wiped when the conversation ends. Because that environment is temporary, context that must last is stored in Memory, with short-term memory for the current conversation and long-term memory extracted in the background. Spot capacity can be reclaimed, so the workload must tolerate interruption
- **Kiro Crew**: A long-running agent has a limited context window, so Auto Compact is needed, but each compaction loses some detail. Important rules should therefore be enforced by Guardrails outside the model instead of relying on memory alone

#### Access Control and Resource Sharing

- **Resource Access Manager**: Create a resource once and share it instead of duplicating it in every account, and shared subnets let several teams use one network. Sharing alone is coarse, so SCPs are used as guardrails
- **IAM policy and SCP**: An SCP is a ceiling, not a grant. Effective permissions are the intersection of both, and an explicit deny always wins, which is how no one exceeds the ceiling

#### Testing Before Deployment

- **Early review**: Checking Terraform code on every pull request catches infrastructure errors before they reach an environment
- **Automated pentest**: Testing like a real user on SIT/UAT validates the system before real deployment, as a complement to rather than a replacement for review by security staff
- **Agent safety**: Blocking destructive actions and secret leaks keeps an always-on AI Agent safe to operate

### Applying to Work

- **Apply AI agents from Amazon Bedrock** in the project: Use Runtime for isolated execution and Memory to keep context
- **Use the testing experience**: Check the project before deployment, with infrastructure code review on pull requests and testing on a test environment
- **Measure latency by stage**: When building conversational features, measure each stage and the slowest cases
- **Set guardrails for AI agents**: Limit what an agent may delete or expose, and enforce the rules outside the model
- **Control permissions across accounts**: Combine IAM policies with SCPs and share resources instead of duplicating them

### Event Experience

Attended the **“First Cloud AI Journey Meet Up”**, held from 09:00 to 12:00 on 24/10/2026 on the 26th floor of Bitexco Financial Tower, as an attendee. Key experiences included:

#### Live demo and technical Q&A
- A live demo of an AI calling to run a preliminary interview in Vietnamese, and a technical Q&A at the end on context, memory and guardrails.

#### Networking and discussions
- Had the chance to **talk directly** with the speakers and other attendees to better understand **real processes and projects** in companies.

#### Scale of real-world projects
- Saw the **scale** of a real-world project through the products the speakers presented.

#### Some event photos
![Group photo at First Cloud AI Journey Meet Up](/images/4-EventParticipated/4.2-Event2/event-2-group.jpg)

![Photo at First Cloud AI Journey Meet Up](/images/4-EventParticipated/4.2-Event2/event-2-fcaj.jpg)

> Overall, the event provided real-world experience on AI and testing, and a clearer view of the scale of real projects in companies.
