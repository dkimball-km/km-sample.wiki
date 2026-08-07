# Consumption-Based Pricing
Pay-as-you-go, OPEX rather than CAPEX, is the rule in public clouds. If you use more compute this quarter, you pay more; if you use less, you pay less. This is called consumption-based pricing.

# Reservations
Purely consumption-based pricing is hard to administer, and cloud providers compensate by charging relatively high prices for it. If you can predict baseline load (so that you're in a situation where a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) might be a viable choice), Azure offers Reservations as a cheaper alternative.

When you buy a Reservation, you pre-pay for a certain quantity of a certain kind of [compute](Azure-Implement-Compute), or various other Azure resources (storage, bandwidth, etc.), for 1 or 3 years, all in advance. In exchange, you get a discount of up to 72%. You don't get your money back if some of the reserved resources go unused.

# Savings Plans
Azure also offers savings plans for compute, with an up to 65% discount.

Here you commit to spending a certain amount of money per hour on compute, across all compute resources (VMs, App Service, Container Instances, Functions, and AKS), at a discount. Commit to $5 an hour of compute spend, and Azure charges you $5 every hour, while giving you $7.70 of compute, of whatever mix you use. Pay-as-you-go rates only kick in once you've used all of this compute.

Savings plans are an excellent choice when you know your target spend (a [Cost Predictability](CloudPhilosophy-Benefits-ReliabilityAndPredictability#cost-predictability) consideration), but you're flexible on how that compute will be used.

Savings plans give you more flexibility than a Reservation, where you're committing to use a definite amount of compute of a definite type. (You can't buy a Functions reservation and use it on containers, for example.)

# Spot VMs
For workloads that can tolerate interruption, you can rent Spot Virtual Machines, with an up to 90% discount. These run when compute in their Region is cheap and pause when it gets expensive again; they're a good way to process a large batch overnight.

Spot VMs will normally run [Azure Batch Processing](Azure-Implement-Native#Azure-Batch-Processing).

# Pros and Cons
Of these four pricing options:
* Consumption-based pricing gives you flexibility, at a relatively high price.
* Reservations give you [Cost Predictability](CloudPhilosophy-Benefits-ReliabilityAndPredictability#cost-predictability) at a steep discount, but you give up a great deal of flexibility.
* Savings Plans offer more flexibility than Reservations, and an equal amount of [Cost Predictability](CloudPhilosophy-Benefits-ReliabilityAndPredictability#cost-predictability), but a slightly higher price.
* Spot VMs give up both predictability and flexibility, but offer the lowest cost.

Most organizations will use a mix of all four.