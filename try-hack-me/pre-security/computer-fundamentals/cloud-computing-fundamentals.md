# Cloud Computing Fundamentals

**Path:** Pre Security
**Date completed:** 
**Time spent:** 

## What this room covered
An introduction to cloud computing: how servers evolved into the cloud, the main benefits, deployment and service models, and the major vendors. The hands-on task deployed a small environment in a simulated AWS-style console and used the billing view to see how instance choices affect cost.

## Key concepts

**Why the cloud**
- Cloud computing means using computing resources over the internet instead of running everything on one machine in one location.
- It grew out of businesses wanting lower costs, better use of resources, and easier scaling.

**Characteristics and benefits**
- Scalability: scale resources up or down as demand changes.
- On-demand self-service: create or remove servers and storage instantly, with no waiting for hardware.
- Pay for what you use: charged on usage, not upfront hardware costs.
- Security: providers secure the underlying infrastructure (the customer still has responsibilities, depending on the service model).
- High availability: the application keeps running if part of the system fails.
- Global access: users can reach the application from anywhere.

**Deployment types**
- Public cloud: affordable, easy to scale, no infrastructure to manage. Used by startups, websites and global apps.
- Private cloud: more control, customisation and compliance. Used by banks, healthcare and government.
- Hybrid cloud: sensitive data stays private while the public cloud handles spikes in demand, for example e-commerce.

**Service models**
- IaaS: rent virtual servers, storage and networking. You manage the OS and application; the provider manages the hardware.
- PaaS: the provider manages infrastructure and OS. You focus on building and deploying the application.
- SaaS: a complete application delivered over the internet (Gmail, Zoom). The provider manages everything.

**Major vendors**
- AWS (market leader), Microsoft Azure (strong in enterprise and hybrid), Google Cloud Platform (data analytics, AI/ML), Alibaba Cloud (Asia), IBM Cloud (hybrid and AI), Oracle Cloud (enterprise apps and databases).

**AWS terms used in the lab**
- EC2: a virtual computer in the cloud, with its own CPU and RAM.
- Instance type (t3, m5, etc.): defines how powerful the instance is. Bigger means more power and higher cost; smaller means less power and lower cost.
- Region: a geographical location where resources are hosted.

## What I did hands-on
Used a simulated cloud console to build a small environment for a security training app, following the IaaS model (full OS access is useful for installing tools and simulating attacks and defences):
- Created `application-interface` (t3.micro, running).
- Created `study-machine-1` and `study-machine-2` (m5.large, running).
- Checked the Billing section to see the cost per instance type and the total.
- Stopped both study machines and checked Billing again to confirm the cost dropped.

Takeaway: stopping unused instances is a simple, immediate way to control cloud spend.

## What I got stuck on
Nothing. The concepts were already familiar from AWS Certified Cloud Practitioner and Azure Fundamentals.

## Going further: the shared responsibility model
The room says providers secure the infrastructure, but security is split between provider and customer. The provider is responsible for security **of** the cloud (data centres, hardware, the virtualisation layer, core networking). The customer is responsible for security **in** the cloud (their data, who can access it, and how their resources are configured). The split shifts with the service model:

| Layer | IaaS | PaaS | SaaS |
|-------|------|------|------|
| Physical data centre, hardware | Provider | Provider | Provider |
| Virtualisation and core network | Provider | Provider | Provider |
| Operating system and patching | **Customer** | Provider | Provider |
| Runtime and middleware | **Customer** | Provider | Provider |
| Application code and its security | **Customer** | **Customer** | Provider |
| Network and firewall configuration | **Customer** | **Customer** | Provider (limited customer settings) |
| Identity and access management | **Customer** | **Customer** | **Customer** |
| Data and its classification | **Customer** | **Customer** | **Customer** |

Always the customer's responsibility, in every model: their data, identities and access (strong authentication, least privilege), and correct configuration of the services they use.

**Link to the lab:** EC2 is IaaS, so for the three instances I created, patching the OS, hardening it, installing security tooling and restricting network access would all fall to me, not AWS.

**Why it matters for security work:** most cloud breaches come from the customer side of the line, not from the provider's infrastructure. Typical examples are publicly exposed storage buckets, overly permissive firewall or security group rules, weak or unused-but-active credentials, and unpatched OS images. These are the kinds of misconfigurations a SOC analyst or AppSec engineer ends up detecting and investigating.
