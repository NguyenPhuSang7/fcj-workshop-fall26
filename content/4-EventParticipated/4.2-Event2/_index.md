---
title: "Event 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: “AWS Student Community Day Vietnam 2026”

### Event Objectives

- Bring together students in Vietnam who are interested in **Cloud & AI**
- Give students practical Cloud & AI knowledge directly from experienced speakers
- Help students grow their network with the tech community in Ho Chi Minh City
- Share the story of the **AWS Student Builder Groups** at HUFLIT, HCMUTE, PTIT and SGU, the four groups that co-organized the event

### Event Details

- **Time:** 08:30 – 11:30, Saturday, November 21, 2026
- **Venue:** Level 26, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City

### Speakers

- **Leaders of the AWS Student Builder Groups** at HUFLIT, HCMUTE, PTIT HCM and SGU
- **Speaker of the session** “Enterprise Cloud Environment Security”

### Key Highlights

#### The founding stories of the AWS Student Builder Groups

- The leaders of the groups at HUFLIT, HCMUTE, PTIT HCM and SGU each shared what their first days were like when they started a Student Builder Group at their school
- They talked openly about the difficulties they faced when starting out
- They encouraged students to keep going on the path of a builder

#### Enterprise Cloud Environment Security

The session explained that a system should be protected in **5 layers**, and that effective security needs several layers that work together and are regularly verified:

- **Edge layer:** DDoS protection, website protection, and control of access from the Internet
- **Network layer:** network segmentation, routing, and segmentation policies
- **Application layer:** Security Groups, container network policies, and identity
- **Inspection layer:** inspect the traffic that matters at the network and application layers
- **Monitoring layer:** network logs, anomaly detection, connection checks, and IaC

#### Network security services available on AWS

- **Security Groups:** control which connections are allowed to and from EC2
- **Network ACLs:** filter traffic at the subnet level, with both allow and deny rules
- **Route Tables / Transit Gateway:** decide how traffic is routed and how networks connect to each other
- **AWS Network Firewall:** inspect traffic, filter domains, and detect attacks
- **AWS WAF / Shield:** protect web applications and reduce the impact of DDoS attacks
- **Route 53 Resolver DNS Firewall:** control which domain names can be resolved through DNS

### Key Takeaways

- A student community can start small; what keeps it going is people who are willing to continue through the early difficulties
- Security can't rely on a single service. Each layer covers a different risk, and the layers need to support each other
- Each AWS security service works at a specific level (instance, subnet, network, application or DNS), so I need to know which one fits which problem

### Applying to Work

- Design projects with security in layers from the start instead of adding it at the end
- Use Security Groups and Network ACLs together to control traffic at both the instance and subnet level
- Put AWS WAF in front of public web applications, and turn on network logs to spot unusual activity
- Define security settings with IaC so they are consistent and easy to review

### Event Experience

**AWS Student Community Day Vietnam 2026** was a motivating event for me. I learned both about building a student tech community and about how to secure a system on AWS. Highlights:

#### Inspiration from the student leaders

- Hearing how each Student Builder Group started from nothing showed me that anyone can begin the builder journey
- Their honest stories about the hard parts, and their encouragement to keep going, motivated me to keep learning and building

#### Practical security knowledge

- The 5-layer security model gave me a clear way to think about protecting a system from the edge to monitoring
- Mapping each layer to specific AWS services helped me understand when to use each one

#### Networking

- I met students from other universities who share an interest in Cloud & AI
- The Q&A sessions and minigames (Quiz Quest and Word Quest) made the event lively and easy to join

#### Some event photos

![Event2-Checkin](/images/4-EventParticipated/4.2.Event2/event2-checkin.jpg)
 
![5 layers of system security](/images/4-EventParticipated/4.2.Event2/event2-security-layers.jpg)

![Network security services on AWS](/images/4-EventParticipated/4.2.Event2/event2-aws-security-services.jpg)
