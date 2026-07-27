# High Availability
This guarantee is the quality of SLA (Service Level Agreement) a given cloud service provides. What percentage of the time will the service avoid unscheduled downtime, by either being up, or being down for planned and scheduled maintenance?

(A system going down for planned maintenance does not count as downtime in SLA terms. But Azure staggers its planned maintenance, so that it never produces downtime for customers.)

## What are Nines?
High availability is traditionally expressed in "nines."
* Two nines, 99% availability, means that the service will experience not more than 3 days and 16 hours of unscheduled downtime per year. For a hospital or a bank, this is not nearly good enough.
* Three nines mean 8 hours 46 minutes of unscheduled downtime per year. Many hospitals and banks are still on three nines, but are trying to move to four.
* Four nines mean 52 minutes 34 seconds of unscheduled downtime per year; many hospitals and banks guarantee four nines for their entire system.
* Five nines -- 5 minutes and 15 seconds of uptime per year -- is, as of June 2026, a Holy Grail that might or might not be worth pursuing at the full-system level. The core payment processors -- Visa, Mastercard, Stripe -- have reached five nines for their core transaction paths, four for ancillary services.
* SWIFT doesn't have nines at all, but targets 100% uptime.

In payment processing and especially healthcare, unplanned downtime carries very serious costs. Loss of a payment processor even temporarily can snarl automated systems and cause immense trouble for consumers, while downtime in healthcare means surgery postponed, radiology halted, admissions delayed, prescriptions impossible to check, and therefore, potentially, people killed.

In more purely commercial lines of work, low reliability or breaches of SLA don't mean deaths, and they don't mean fouled-up downstream systems, but they still mean loss of revenue. Any organization that does a lot of work over the Internet is going to need to think about its uptime SLA, and a great way to get a high SLA is to buy cloud services.

But more nines come at a price -- whether greater expenses for internal IT, or a higher fee from a cloud services provider -- and normally require more complexity in one's software.

The nines of your organization are the fewest nines that any of your products provide.  In Azure, this is called your composite SLA.

## Azure and Nines
Azure's various products come with an SLA as one of their features. Not all of them offer the same number of nines; some only offer three, meaning that they require some supporting software infrastructure before they're suitable for a high-uptime application.

## Implementation
Azure implements High Availability through Fault Domains and Update Domains. Fault Domains protect against hardware failures; Update Domains protect against outages during planned maintenance.

By default, Azure guarantees high availability for all data storage, by maintaining at least three copies of every piece of data you've written to it, each in a different data center. (Three copies in separate data centers are in fact the _least_ robust Azure storage solution! For more on this, see [Storage Service Types](Azure-StorageTypes).)

But it doesn't provide high availability for compute by default. The usual Azure compute is "Zonal," which will go down if its [Zone](Azure-PhysicalImplementation) goes down. There's an alternative mode of deploying compute, Zone-Redundant, which does provide high availability.

This is not normally a fault, especially when working with stateless software (which is much more scalable, as discussed below, than stateful). You can save the input that you sent to the software, wait for the software to return output, and re-send the input if the software runs into trouble.

But this question does require awareness, and a conscious decision one way or the other.

## High Availability versus Reliability
High Availability is about the cloud's resilience against the sort of problems that you can formulate a step-by-step plan to solve, and predict the cost of solving. This plan might have some branches in it, and the predicted amount of money might only be right within an order of magnitude -- but a linear plan can solve this. These are issues like "a server failed" or "a backhoe cut a fiber-optic cable."

Reliability is for managing and mitigating bigger problems that can't be solved in a linear, semi-predictable manner: problems like "an ice storm just shut down Texas' power grid" or "a civil war started in Libya and the .ly domain registrar is taking artillery fire."

High Availability is achieved within a single [Region](Azure-LogicalOrganization); Reliability requires multiple Regions, one for primary use (called Active in Azure terminology), one as a failover (called Passive). Sometimes you see Active-Active reliability configurations, with a system running in two Regions at the same time, and synchronizing across them.

# Scalability
Clouds allow you to buy what services you need, when you need them; to get a compute peaker plant. Buying peaker compute will be expensive, but there are only two alternatives: buying enough compute to handle your maximum level of load, and having it mostly sit idle; or just not having enough compute to handle maximum loads, which isn't a very promising choice for anyone, and isn't an option at all if high availability is a must. This is why high availability and scalability are linked: because if your system is up but unresponsive to some users, then as far as they're concerned, it's down.

## Two Kinds of Scalability
There are two kinds of scalability, vertical and horizontal.

### Vertical
Vertical scaling means adding processing power to a virtual machine on the fly (or, likewise, removing it). Vertical scaling is limited by the VM software; there's generally only so powerful you can make a single VM. A VM may also have to be taken down and restarted in order to make it more powerful, although PaaS services can scale vertically without downtime.

### Horizontal
Horizontal scaling means deploying VMs in parallel, to get more total throughput on a task that can't be sped up by adding more compute. This has many parallels in the non-software world; the US didn't produce one Liberty ship every 30 seconds by having extremely fast shipyard workers, but by having countless Liberty ships in production at the same time. And unlike real-world production lines, cloud "production lines" can be effortlessly closed when demand ends and the crisis is past.

## Considerations
Vertical scaling is generally less practical than horizontal. It often requires downtime, and there are many tasks that can only benefit so much from having a higher clock speed.

Stateless software is much easier to scale horizontally, although stateful software can still be horizontally scaled with the right software architecture: [sharding](https://en.wikipedia.org/wiki/Shard_(database_architecture)) or [distributed consensus](https://en.wikipedia.org/wiki/Consensus_(computer_science)).

## Elasticity
Elasticity is related to this. Scalability is the ability to scale, vertically or horizontally. Elasticity is the act of scaling, done automatically by Azure software, often in response to CPU utilization or a growing queue.