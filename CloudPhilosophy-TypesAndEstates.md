There are four cloud deployment models, and three service models that the cloud can provide.

# Cloud Estates
Your entire deployment -- your deployment model and your mix of service models within it -- is called your "cloud estate."

# Deployment Models
## Public cloud
A public cloud is the most familiar kind: Microsoft Azure, Amazon AWS, and the like. A dedicated, third-party cloud provider runs the cloud, and rents out [compute](Azure-Implement-Compute) from it to various customers. This gives the full benefits of outsourcing some or all of the IT department, including granting strong disaster resilience.

### Pros
A public cloud acts as a high-quality outsourced IT department, outsourcing even the element of purchasing hardware (and finding the right depreciation schedule for it).

It also gives very strong disaster recovery, through the two cloud benefits of [High Availability](https://github.com/dkimball-km/km-sample/wiki/CloudPhilosophy-Benefits-HighAvailabilityAndScalability) and [Reliability](https://github.com/dkimball-km/km-sample/wiki/CloudPhilosophy-Benefits-ReliabilityAndPredictability).

### Cons
You have to pay for it. Quality outsourcing is expensive, and the cloud is no exception.

Security is also a potential risk, although the cloud providers take security very seriously. The top three cloud providers -- Amazon, Google, and Microsoft -- all offer regulatory-compliant clouds for US government use, and other cloud solutions for other highly sensitive data.

### When is this best?
A non-technical company, especially a small, young one, is generally better off outsourcing its IT tasks to a cloud provider than hiring and vetting their own IT staff.

A company with spiky, unpredictable demand for bandwidth and processing power is better off with a public cloud. A company which does the main body of its work in the physical world, using the Internet for communicating with customers and doing IoT communications with its finished devices, is likely to be better off with a public cloud as well.

## Private cloud
A private cloud is owned and administered by a single company for its internal use. This consists of taking the company's existing data centers and overlaying cloud software on them, a bit like the pre-cloud model of grid computing. The most common software for this approach is an open-source product, OpenStack. But some organizations will use in-house software to run their private cloud.

### Pros
A private cloud offers a narrow but real advantage: your data is never on anyone else's physical servers, not even in encrypted form.

If your IT utilization is predictable -- if you know roughly how much processing power, bandwidth, and data storage space you're going to use in the coming quarter -- it can be cheaper to set these things up in your own data centers than to buy them from a cloud provider.

A private cloud is generally easier and more convenient to run than the same data centers without cloud software.

### Cons
Everything else. A private cloud cloud compromises all of the cloud's benefits, even its accounting benefits.

### When is this best?
Most of the time, a company running a private cloud is running it because they've been in business since before 2006, and they're accustomed to running their own data centers.

But a company designed from the ground up _might_ consciously choose a private cloud, under just the right circumstances: if their data is highly sensitive, their need for [compute](Azure-Implement-Compute) highly predictable, or both.

## Hybrid cloud
A hybrid cloud is a private cloud that has a connection to a public cloud, and can ramp up public-cloud use in response to surges of demand.

### Pros
A common use of hybrid clouds is [cloud bursting](https://azure.microsoft.com/en-us/resources/cloud-computing-dictionary/what-is-cloud-bursting/). A data center of your own provides baseline [compute](Azure-Implement-Compute); then, when anomalously large amounts of traffic come in, you rent compute from Azure or GCP or AWS until the demand passes. The analogy to this in the physical world is a peaker plant like [Dinorwig Power Station](https://en.wikipedia.org/wiki/Dinorwig_Power_Station), which switches on during TV commercials in the British Isles, when everyone goes to the kitchen and turns on their electric kettles.

A hybrid cloud can also be kept more secure than a public cloud. It might be that only certain tasks or subtasks are ever sent out to the public cloud. A health insurance provider might only send out anonymous records, linked to a customer/patient only by their internal patient ID.

They generally have less latency than a public cloud; the speed of light is constant, and even the highest-bandwidth fiber-optic cable still has to send data into the cloud and get it back after it's been processed.

### Cons
High cost, with CAPEX as well as OPEX necessary; you're still maintaining your own IT department.

High complexity.

Most cloud benefits are at least a little compromised, as with private clouds.

### When is this best?
When you're using a lot of [compute](Azure-Implement-Compute), and you have a predictable baseline level of demand combined with spikes in utilization, so that you need the compute equivalent of a peaker plant.

When regulations mandate that certain data must stay on the premises, making a fully public-cloud solution impossible.

When a legacy system can't be fully ported into an existing public cloud.

When you're in the process of migrating from a private cloud, or from non-cloud data centers, to a public cloud, but the migration isn't yet complete. (Multiclouds, just below, are also sometimes temporary states, brought on by data migration.)

## Multi-Cloud
An architecture where your cloud estate includes two or more public clouds.

(If your HR team is using Salesforce and your software-engineering team is using a single cloud, you don't have a multi-cloud. This term is only used when a single estate includes multiple public clouds.)

### Pros
One cloud might offer a better form of a particular service than another, enough to make this complexity worth the expense.

### Cons
High expense and complexity.

A need for a lot of IT staff.

### When is this best?
When there's an urgent need for a form of functionality that another public cloud provides more effectively than your main one.

When you're in the process of converting from one cloud to another.

When a full conversion from one cloud to another isn't worth it.

When you've bought another company that uses a different cloud.

When risk diversification is so important than it's worth the extra complexity.

## Azure software for hybrid clouds and multiclouds
Azure provides two pieces of software useful for managing these situations, [Azure Arc](Azure-MgmtGov-Tools-Arc) and [Azure VMWare Solution (AVS)](Azure-Implement-AVS).

# Service Models
## IaaS
"Infrastructure as a Service." The cloud provider furnishes the hardware, network connectivity, and the physical side of computing: power, cooling, physical security, and the like.

The customer provides and maintains everything else, even the OS, network configuration, and database and storage configuration.

You rent blank hardware, and do as you see fit.

### Pros
Total platform independence. If you need to run PDP-11 software in the cloud, this is how you do it.

### Cons
Complete control over software makes it easy to make mistakes, especially falling behind on OS security patches.

### Use Cases
[Lift-and-Shift](Azure-Implement-LiftShift): taking an on-premises data center, and moving everything from it to a cloud, to take advantage of higher cloud reliability, while changing nothing else. Modernizations, if any, can be done later on. [Azure VMWare Solution (AVS)](Azure-Implement-AVS) is designed to facilitate lift-and-shift migrations.

Testing and development -- such as bug replication on different OSes, or seeing differences in behavior from one OS or configuration to the next.

Legacy applications that can't be [containerized](Azure-Implement-Native-Containers), and can't be affordably modernized

Situations that need custom networking

Anything that needs full control over OS or drivers

Specialized workloads, like using cloud VMs to emulate GPUs

## PaaS
"Platform as a Service." A hybrid solution that evolved over time.

In addition to what IaaS provides, the cloud provider furnishes the operating system, software development tools, a software runtime (.NET, Java, Node.js, etc.), cloud-administration middleware, analytics services, and everything else DevOps. This even includes buying licenses for relevant software, as well as applying patches.

The customer develops, or otherwise provides, the application; handles device provisioning and user accounts; and manages the data.

Networking and application-security functions might be the responsibility of the customer or of the cloud provider, depending on the particular PaaS cloud. In Azure PaaS, Azure handles platform-level security, the customer handles app-level security, and networking responsibilities vary on a service-to-service basis.

### Pros
Fewer routine administrative tasks than IaaS.

Less room to fall behind on OS security patches, or otherwise make serious mistakes.

Turnkey solutions for software licenses and many other things.

### Cons
Not suitable for lift-and-shift across platforms.

Requires modernization of legacy software.

Drivers are limited to what the PaaS platform provides.

It's sometimes possible to get software licenses cheaper by buying them on one's own.

### Use Cases
Greenfield software development, especially for programs meant to live in this cloud (as SaaS solutions, just below).

Integrating the PaaS platform into one's software development. The customer's developers can focus purely on the business logic, using the cloud provider's middleware.

The cloud provider's analytics software is likely to be cheaper, more feature-complete, and more robust than a roll-your-own solution, which you'd need in IaaS.

Turnkey solutions for routine cloud tasks. Your organization shouldn't write a load balancer unless it's in the load-balancing business.

## SaaS
"Software as a Service." The cloud provider furnishes a turnkey software solution (including scaling, stateless architecture, parallelization, compute-module parallelization, etc.), which they update over time. The customer just sets up user profiles, provisions devices, and has their people start putting in data.

The classic example is Salesforce. CRM, customer relations management, is a necessary task for everyone, but a differentiator for no one.

From the perspective of a private citizen who uses them, online brokerages, e-mail providers, and Web games are SaaS cloud products.

### Pros
Everything is available out of the box. Minimal setup; no need for new software development.

### Cons
Can get expensive.

If this area could have been a differentiator for you, it won't be if you're using standard software.

### Use Cases
CRM

E-mail and messaging

Video chat

Software-lifecycle tools

Accounting products