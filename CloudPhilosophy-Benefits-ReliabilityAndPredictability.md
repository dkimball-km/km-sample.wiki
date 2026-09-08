# Reliability
This is the ability to handle failures on the large scale of a [Region](Azure-LogicalOrganization), seamlessly rolling over work and functionality to another region that's not having trouble. It's one of the biggest advantages of contracting with a big cloud provider. A private cloud can't deliver this benefit, except for the very largest organizations.

This comes at a cost for the cloud provider: replicated storage and all the headaches that creates; processes for automatic rerouting, region failover, fault isolation. But that's what you're paying the cloud provider for.

Reliability is measured in two ways. The Recovery Time Objective (RTO) is how long it will take for the system to be usable again, after a Region goes down; the Recovery Point Objective (RPO) is how much data will be lost, typically a few minutes' worth of data.

Azure's philosophy for cloud reliability is that failures are inevitable, but outages are optional.

## Reliability versus High Availability
High Availability is concerned with hardware faults and other knowable, manageable problems. It covers individual servers failing, a server rack having problems, a backhoe cutting a fiber-optic cable: problems that have solutions that can be planned, predicted, and budgeted.

Reliability is concerned with large-scale issues that afflict an entire [Region](Azure-LogicalOrganization) at once, and that don't have a straightforward solution that can be implemented in a foreseeable amount of time. The Libyan Civil War was a humanitarian disaster first and foremost, but it was also a reliability issue of this sort, for the .ly domain registrar. A major natural disaster -- an earthquake, a hurricane, an ice storm -- might also create a reliability issue, as the whole of a Region finds itself with a power outage and no guarantee about when it will be restored.

High Availability issues can be solved by redundancy at the hardware level, and are generally invisible to customers. Reliability issues can only be solved by failing over to another Region.

## Implementing Reliability
To deliver reliability, Azure creates "region pairs," close enough to each other that latency won't be too extreme, but far enough away that they shouldn't be affected by the same issues at the same time. East US, for example, is paired with West US; West Europe is paired with North Europe; Japan East is paired with Japan West. There are even a few asymmetrical region pairs.

Most cloud estates are set up in one primary Region (called Active in Azure terminology), with a secondary region (called Passive) which is backed up from the primary one, so that the Azure cloud can fail over to it if the primary Region has problems. Sometimes you'll see Active-Active configurations instead, if an organization has extensive business in two paired Regions, and is concerned about latency as well as reliability.

As with High Availability, Azure's Reliability options are more robust for stored data than for compute. Geo-redundancy is the act of replicating data across Regions, which is provided automatically for data storage. Geo-failover is the act of switching your compute from the active region to the (formerly) passive; this has to be done manually (or by software you've written, in response to specific developments).

[Traffic Manager](Azure-Networking-Performance-TrafficManager) and [Front Door](Azure-Networking-Performance-FrontDoor) can facilitate geo-failover.

# Predictability
There are two subdomains here, performance predictability (primarily a technical problem) and cost predictability (primarily a business and economic one). There's a tradeoff between the two; more accurate prediction of one means less accurate prediction of the other. But this tradeoff is only in extreme cases. Good administration can push the Pareto frontier out very far, especially as you gain experience with a particular application in a particular cloud.

## Performance Predictability
Performance predictability covers auto-scaling in response to spikes, and load-balancing within the cloud. It's much easier when one's software is stateless, and so can be seamlessly parallelized. Good data caching also helps.

Performance predictability is a relative of high availability, since a running system that's not responding to a particular user might as well be experiencing an outage, as far as that user is concerned.

Azure provides a turnkey solution for performance predictability, with its [Autoscale](Azure-MgmtGov-Tools-Monitor#azure-autoscale) service. This can be set up to expand your compute and other resources in response to a growing queue of requests, or level of CPU utilization, or various other metrics -- whether provided by Azure, or specified by your application.

In theory, you could load-balance across clouds in a multicloud architecture, but no one does this in practice. You'd be back in the territory of writing your own load-balancing software again; not even [Azure Arc](Azure-MgmtGov-Tools-Arc) provides cross-cloud load balancing.

## Cost Predictability
Adding extra compute gets expensive; cost predictability seeks to make sure that your cloud estate's expenditures stay within bounds. [Cost Management](Azure-MgmtGov-CostManagement) is an extensive subject in Azure, but Microsoft is on its customers' team here; the Azure cloud's philosophy is to make money by providing a quality service, rather than by nickle-and-diming.

Subtasks of maintaining cost predictability include:
* Creating and using [Reservations](Azure-MgmtGov-CostManagement-CostOptimizations#Reservations) and [Savings Plans](Azure-MgmtGov-CostManagement-CostOptimizations#savings-plans)
* Tracking cloud-resource use in real time, with [Azure Monitor](Azure-MgmtGov-Tools-Monitor) and [Azure Portal](Azure-MgmtGov-Tools-Portal).
* Monitoring resources and patterns of using them, to make sure they're being used efficiently, using [Azure Monitor](Azure-MgmtGov-Tools-Monitor) and a number of other tools: [Azure Advisor](Azure-MgmtGov-Tools-Advisor), [Azure Arc](Azure-MgmtGov-Tools-Arc), the pre-deployment [Pricing Calculator](Azure-MgmtGov-CostManagement-BeforeDeployment#pricing-calculator), and [Cost Management](Azure-MgmtGov-CostManagement).
* Applying data analytics, with [Azure Monitor](Azure-MgmtGov-Tools-Monitor) and sometimes [Azure Databricks](Azure-AIML#Databricks), to find other optimizations that can be made.

[Tagging](Azure-MgmtGov-Organization-Tagging) your compute resources allows you to see which teams and projects are consuming more or less compute. It's a vital part of predicting and controlling costs.

## Reconciling the Two
A maximum limit of acceptable spending means that your application will get bogged down in critical moments. So cloud deployments are generally either performance-first or cost-first.

Performance-first can get very expensive. It's used by hospitals, banks, and other organizations where slowness and unresponsiveness are absolutely unacceptable, and as much money as it takes can be mobilized to solve the problem.

Cost-first is mostly used by ordinary businesses, and ordinary nonprofits. It accepts degraded performance in pathological conditions, because the money necessary for perfect performance just isn't there.

But in practice, a public cloud can give most organizations both better performance and lower costs than they could get on their own. Careful attention to the application can give further Pareto improvements, increasing both at once.