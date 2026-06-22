# Reliability
This is the ability to handle failures on the large scale of a [cloud region](Azure-LogicalOrganization), seamlessly rolling over work and functionality to another region that's not having trouble. It's one of the biggest advantages of contracting with a big cloud provider; and it's an advantage that a private cloud is unlikely to deliver, except for the very largest organizations.

It comes at a cost for the cloud provider: replicated storage and all the headaches that creates; processes for automatic rerouting, region failover, fault isolation. But that's what you're paying the cloud provider for. Most private clouds can't approach this level of reliability, unless they're built for an organization that's already on the scale of Microsoft, Amazon, Google, Facebook, or the US government.

Azure's philosophy for cloud reliability is that failures are inevitable, but outages are optional.

## Reliability versus High Availability
High Availability is concerned with hardware faults and other knowable, manageable problems. It covers individual servers failing, a server rack having problems, a backhoe cutting a fiber-optic cable: problems that have solutions that can be planned, predicted, and budgeted.

Reliability is concerned with large-scale issues that afflict an entire [cloud region](Azure-LogicalOrganization) at once, and that don't have a straightforward solution that can be implemented in a foreseeable amount of time. The Libyan Civil War was a humanitarian disaster first and foremost, but it was also a reliability issue of this sort, for the .ly domain registrar. A major natural disaster -- an earthquake, a hurricane, an ice storm -- might also create a reliability issue, as the whole of a region finds itself with a power outage and no guarantee about when it will be restored.

High Availability issues can be solved by redundancy at the hardware level, and are generally invisible to customers. Reliability issues can only be solved by failing over to another region.

# Predictability
There are two subdomains here, performance predictability (primarily a technical problem) and cost predictability (primarily a business and economic one). There's a tradeoff between the two; more accurate prediction of one means less accurate prediction of the other. But this tradeoff is only in extreme cases. Good administration can push the Pareto frontier out very far, especially as you gain experience with a particular application in a particular cloud.

## Performance Predictability
Auto-scaling in response to spikes; load balancing within the cloud; a relative of high availability. Caching data; parallelizing, enabled by stateless design.

You _could_ load-balance across clouds, in a multicloud architecture, but hardly anyone does. You'd be back in the territory of writing your own load-balancing software again; not even Azure Arc provides cross-cloud load balancing.

## Cost Predictability
Tracking cloud-resource use in real time, with [Azure Monitor](Azure-MgmtGov-Tools-Monitor) and [Azure Portal](Azure-MgmtGov-Tools-Portal). Monitoring resources and patterns of using them, to make sure they're being used efficiently. ([Azure Monitor](Azure-MgmtGov-Tools-Monitor) and [Azure Advisor](Azure-MgmtGov-Tools-Advisor) are the main tools for this task, but [Azure Arc](Azure-MgmtGov-Tools-Arc), the pre-deployment [Pricing Calculator](Azure-MgmtGov-CostManagement-PricingCalculator), and [Cost Management](Azure-MgmtGov-CostManagement) also have roles to play.) Applying data analytics, to find other optimizations that can be made.

## Reconciling the Two
A maximum limit of acceptable spending means that your application will get bogged down in critical moments. So cloud deployments are generally either performance-first or cost-first.

Performance-first can get very expensive. It's used by hospitals, banks, and other organizations where slowness and unresponsiveness are absolutely unacceptable, and as much money as it takes can be mobilized to solve the problem.

Cost-first is for ordinary businesses (and ordinary nonprofits). It accepts degraded performance in pathological conditions, because the money necessary for perfect performance just isn't there.

But in practice, a public cloud can give most organizations both better performance and lower costs than they could get on their own. Careful attention to the application can give further Pareto improvements, increasing both at once.