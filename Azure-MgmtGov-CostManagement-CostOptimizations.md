# Cost Optimizations
Azure's customers purchase compute and other resources as OPEX, and can have as much of any resource as they want, whenever they want it (more or less). But Microsoft buys hardware and software as CAPEX, and has to work out how much of what resources they'll need to provision.

So whenever you can align your estate's behavior with that of Microsoft's physical hardware, you get a discount. The [private endpoint discount](Azure-Networking-Endpoints#private-endpoints-and-cost-management) is one example of this, and there are many others. The AZ-900 tests three:

## Reservations
When you buy a Reservation, you pre-pay for a certain quantity of a certain kind of [compute](Azure-Implement-Compute), or various other Azure resources ([storage](Azure-Storage), [network bandwidth](Azure-Networking), etc.), for 1 or 3 years, all in advance.

In exchange, you get a discount of up to 72%. But you don't get your money back if some of this reserved resource goes unused.

## Savings Plans
Azure offers savings plans for [compute](Azure-Implement-Compute), with an up to 65% discount. Shorter-term savings plans, and savings plans for high-demand resources, will have lower discounts, but the discounts will still be there. Any certainty at all, on any terms, is very valuable for a cloud provider.

In a savings plan, you commit to spending a certain amount of money per hour on compute, across [all compute resources](Azure-Implement) (VMs, App Service, Container Instances, Functions, and AKS). Commit to $5 an hour of compute spend, and Azure charges you $5 every hour, while giving you as much as $14 of compute, of whatever mix you use. The higher pay-as-you-go rate only kicks in once you've used all of this compute, and [Azure Cost Management](Azure-MgmtGov-CostManagement-CostMgmtTool) can alert you when you're close to this threshold.

Savings plans are an excellent choice when you know your target spend (a [Cost Predictability](CloudPhilosophy-Benefits-ReliabilityAndPredictability#cost-predictability) consideration), but you're flexible on how that compute will be used.

Savings plans give you more flexibility than a Reservation, where you're committing to use a definite amount of compute of a definite type. (You can't buy a [Functions](Azure-Implement-Native-Functions) reservation and use it on [containers](Azure-Implement-Native-Containers), for example.)

## Spot Pricing
For workloads that can tolerate interruption, you can get [Spot Virtual Machines](CloudPhilosophy-ConsumptionBasedPricing#spot-vms), with an up to 90% discount. These run when compute in their [Region](Azure-PhysicalImplementation#Regions) is cheap and pause when it gets expensive again.

[Azure Batch Processing](Azure-Implement-Native#Azure-Batch-Processing) is a very good fit with Spot VMs, since a batch job can be interrupted and resumed at will.

# Pros and Cons
Of the four pricing options that Azure provides:
* [Consumption-based pricing](CloudPhilosophy-ConsumptionBasedPricing) gives you flexibility, at a higher price.
* Reservations give you [Cost Predictability](CloudPhilosophy-Benefits-ReliabilityAndPredictability#cost-predictability) at a steep discount, but you give up a great deal of flexibility.
* Savings Plans offer more flexibility than Reservations, and an equal amount of [Cost Predictability](CloudPhilosophy-Benefits-ReliabilityAndPredictability#cost-predictability), but a slightly higher price.
* Spot VMs give up predictability entirely, but you get a lot of flexibility and the lowest cost of all.

Most cloud estates will use a mix of all four, each to handle different workloads -- different kinds of task.