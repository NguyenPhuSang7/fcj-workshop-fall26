---
title: "Event 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “Cloud Mastery – AI in Enterprise”

### Event Objectives

- Explain why an AI prototype that works on a laptop is not ready for enterprise use
- Introduce the pillars an enterprise AI system needs: security, scalability, reliability and cost
- Show how real companies moved AI agents from prototype to production on AWS
- Introduce **Amazon Bedrock AgentCore** and its main components

### Event Details

- **Time:** 09:00 – 12:00, November 14, 2026
- **Venue:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
- **Format:** Cloud Mastery workshop on AI in Enterprise, held with FPT University

### Speakers

- **Khang Duong** – FCAJ member
- **Phuong Huyen** – AI Engineer Fresher, FPT Software
- **Nguyen Lam Anh** – AI Engineer, FCAJ
- **Huynh An Khuong** – AI Engineer, FPT Software
- **Nguyen Quoc Bao** – Cloud Engineer, AWS First Cloud AI Journey

### Key Highlights

#### From Prototype to Production (Khang Duong)

- The talk used a restaurant analogy: a prototype is a home kitchen, enterprise AI is a restaurant chain, and the cloud is the central kitchen
- **Academic AI vs Enterprise AI:** academic AI aims for accuracy on a clean, fixed dataset used by a few people. Enterprise AI must deliver business value on real, changing data, for millions of users, 24/7
- **An AI system is more than a model.** It also needs a data pipeline, security, scalability, monitoring, reliability and cost control
- **Security:** KMS for data privacy, IAM for access control, and Guardrails for AI-specific risks such as users tricking the model
- **Scalability:** Lambda, Auto Scaling and Load Balancer let capacity follow customer demand instead of staying fixed
- **Reliability & cost:** health checks, retries, failover and alarms for reliability; pay-per-use, right-sizing and caching for cost
- **Use AI wisely:** use a large model only as the orchestrator, give simple tasks to small, cheap models, and cache repeated questions

#### Case studies: from prototype to production (Phuong Huyen)

The talk grouped enterprise challenges into three areas: **Security & Scalability**, **Integration & Context**, and **Observability & Evaluation**.

- **Cox Automotive (Security & Scalability):** agents had to access sensitive data across many brands, with no standard way to run them. Cox standardized on AgentCore Runtime, Identity, Memory, Observability and Bedrock Guardrails. Results: 17 agent solutions in production out of 57 ideas, fleet repair estimates cut from 8–48 hours to about 30 minutes, and production-ready apps within 1 month
- **Mobileye (Integration & Context):** 66% of support tickets were routine status questions, each taking about 15 clicks across backend systems. A hybrid design kept tickets on-premises while a cloud agent on AgentCore Runtime read live data through MCP and kept credentials in Secrets Manager. Results: 98% success rate against a 95% target, ticket response time cut from hours to about 1 minute, and 66% of ticket volume automated
- **Observability & Evaluation:** agents don't throw errors, so every run should be traced and graded, using code checks, LLM-as-a-judge and red teaming. AgentCore Evaluations can run these checks in CI/CD or on live traffic

#### Enterprise challenges and Amazon Bedrock AgentCore (Nguyen Lam Anh)

- **Duolingo case study:** when every team rebuilds the same agent setup, work is repeated. A shared agent platform removes that repetition
- **Strands Agents SDK** is used to build the agent inside your application, connecting the model and tools (for example, an order lookup tool)
- **AgentCore Runtime** runs the agent with managed compute, isolated sessions and scaling
- **What you still own:** business rules, data and tools, and testing. For example, the agent still needs to know what to do when an order is not found
- **The AgentCore map:** Runtime, Identity, Gateway, Memory and Observability

#### The Core of Agent: AgentCore deep dive (Huynh An Khuong & Nguyen Quoc Bao)

- **AgentCore Identity:** separates inbound auth (is this user allowed to call the agent?) from outbound auth (is this agent allowed to access a resource on behalf of the user?). It follows a 5-step flow: inbound, identity capture, agent runs, outbound, tool call. The **Workload Access Token (WAT)** names both the agent and the user it is acting for
- **AgentCore Gateway:** connects many agents to many tools through the Model Context Protocol (MCP), with tool search, tool filtering, fine-grained access control and private connectivity
- **AgentCore Memory:** short-term memory stores raw interactions, while long-term memory extracts insights such as user preferences, summaries and semantic facts. It is serverless, encrypted, organized by namespace, and short-term events can be kept for up to 365 days
- **AgentCore Observability:** "You cannot fix what you cannot see." It traces agent workflows, cost, latency, tokens and tool calls, supports PII redaction, and is OpenTelemetry-compatible so it works with Strands, LangGraph and other frameworks
- **Multi-agent patterns:** routing/supervisor, sequential, parallel, and evaluator–optimizer
- **Building blocks of a real application:** the ReAct loop (reason, act, observe), external and internal tools, RAG for grounded answers with sources, human-in-the-loop approval, and Langfuse for observability
- **Enterprise AI is more than a model:** build (Strands, RAG, tool calling), control (human approval, validation, least privilege), and operate (security, scalability, reliability, cost)

### Key Takeaways

- A working prototype is only the start. Production AI also needs security, scaling, reliability, monitoring and cost control
- Build security and scale into the foundation instead of patching them in later
- Agents only create value when they can reach real systems and live data
- If you can't measure an agent, you can't trust it: set targets before building and log every run
- A shared agent platform, such as AgentCore, saves each team from rebuilding the same setup

### Applying to Work

- Match the model to the task: a large model to orchestrate, smaller models for simple steps, and caching for repeated questions
- Give each agent its own identity and least-privilege permissions, and keep credentials in a vault such as Secrets Manager
- Connect agents to tools through MCP so tools can be shared and controlled in one place
- Trace and evaluate every agent run, with a success target defined before development starts
- Add a human approval step for agent actions that carry real risk

### Event Experience

**Cloud Mastery** gave me a clear picture of what it takes to run AI in an enterprise, from the basic pillars to the specific AgentCore services. Highlights:

#### Learning from the speakers

- The restaurant analogy made the gap between a prototype and an enterprise system easy to understand
- The Cox Automotive and Mobileye case studies showed real numbers from production, which made the benefits concrete

#### Understanding the AgentCore platform

- Seeing each component explained in turn (Runtime, Identity, Gateway, Memory and Observability) helped me understand how they fit together
- The inbound/outbound auth flow and the Workload Access Token clarified how an agent can act for a user safely

#### Lessons learned

- Enterprise AI depends as much on operations and security as on the model itself
- Evaluation and observability should be planned from the beginning, not added after problems appear

#### Some event photos

![Me at the Cloud Mastery workshop](/images/4-EventParticipated/4.3.Event3/event3-selfie.jpg)

![Audience during the Strands Agents session](/images/4-EventParticipated/4.3.Event3/event3-audience.jpg)

![Use AI Wisely: right task, right model](/images/4-EventParticipated/4.3.Event3/event3-use-ai-wisely.jpg)

![Three takeaways from the case studies](/images/4-EventParticipated/4.3.Event3/event3-three-takeaways.jpg)

![Authorization in Bedrock AgentCore Gateway](/images/4-EventParticipated/4.3.Event3/event3-gateway-authorization.jpg)

![AgentCore Memory: build context-aware agents](/images/4-EventParticipated/4.3.Event3/event3-agentcore-memory.jpg)

![AgentCore Memory architecture](/images/4-EventParticipated/4.3.Event3/event3-memory-architecture.jpg)
