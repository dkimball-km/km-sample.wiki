# Definitions
## High Availability
This guarantee is the quality of SLA (Service Level Agreement) a given cloud service provides. What percentage of the time will the service avoid unscheduled downtime, by either being up, or being down for planned and scheduled maintenance?

This is traditionally expressed in "nines." Two nines, 99% availability, means that the service will experience not more than 3 days and 16 hours of unscheduled downtime per year; for a hospital or a bank, this is not nearly good enough. Three nines mean 8 hours 46 minutes of unscheduled downtime per year. Four nines mean 52 minutes 34 seconds of unscheduled downtime per year; many hospitals and banks guarantee four nines for their entire system. Five nines -- 5 minutes and 15 seconds of uptime per year -- is, as of June 2026, a Holy Grail that might or might not be worth pursuing at the full-system level. The core payment processors -- Visa, Mastercard, Stripe -- have reached five nines for their core transaction paths, four for ancillary services. SWIFT doesn't have nines at all, but targets 100% uptime.

In payment processing and especially healthcare, unplanned downtime carries very serious costs. Loss of a payment processor even temporarily can snarl automated systems and cause immense trouble for consumers, while downtime in healthcare means surgery postponed, radiology halted, admissions delayed, prescriptions impossible to check, and therefore, potentially, people killed.

In purely commercial lines of work, low reliability or breaches of SLA don't mean deaths, and they don't mean fouled-up downstream systems, but they still mean loss of revenue. Any organization that does a lot of work over the Internet is going to need to think about its uptime SLA, and a great way to get a high SLA is to buy cloud services.

But more nines come at a price -- whether greater expenses for internal IT, or a higher fee from a cloud services provider -- and normally require more complexity in one's software.

Not all cloud services offer an equal number of nines, and the nines of your organization are the fewest nines that any of your products provide. A cloud service that only offers three nines _can_ be made suitable for hospital use, with suitable design of the surrounding application, but it isn't suitable out of the box.

Azure's various products come with an SLA as one of their features. The training material's video about SLAs ends with a warning to check this, and not to buy three or four nines for a style of business that can't make enough money to cover the cost of them. This is for the purely commercial, of course! Money is no object in healthcare, while regulators will mandate a high SLA even if the need to protect lives didn't already point to it.

### High Availability versus Reliability
High Availability is about the cloud's resilience against the sort of problems that you can formulate a step-by-step plan to solve, and predict the cost of solving. This plan might have some branches in it, and the predicted amount of money might only be right within an order of magnitude -- but a linear plan can solve this. These are issues like "a server failed" or "a backhoe cut a fiber-optic cable."

Reliability is for managing and mitigating bigger problems that can't be solved in a linear, semi-predictable manner: problems like "a civil war started in Libya and the .ly domain registrar is taking artillery fire."

## Scalability
Clouds allow you to buy what services you need, when you need them; to get a compute peaker plant. Buying peaker compute will be expensive, but there are only two alternatives: buying enough compute to handle your maximum level of load, and having it mostly sit idle; or just not having enough compute to handle maximum loads, which isn't a very promising choice for anyone, and isn't an option at all if high availability is a must. This is why high availability and scalability are linked: because if your system is up but unresponsive to some users, then as far as they're concerned, it's down.

There are two kinds of scalability, vertical and horizontal.

Vertical scaling means adding processing power to a virtual machine on the fly (or, likewise, removing it). Vertical scaling is limited by the VM software; there's generally only so powerful you can make a single VM. A VM may also have to be taken down and restarted in order to make it more powerful, although PaaS services can scale vertically without downtime.

Horizontal scaling means deploying VMs in parallel, to get more total throughput on a task that can't be sped up by adding more compute. This has many more parallels in the non-software world; the US didn't produce one Liberty ship every 30 seconds by having extremely fast shipyard workers, but by having countless Liberty ships in production in parallel. And unlike real-world production lines, cloud "production lines" can be effortlessly closed when demand ends and the crisis is past.