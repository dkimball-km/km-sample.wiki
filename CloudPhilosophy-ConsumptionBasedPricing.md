# Consumption-Based Pricing
Pay-as-you-go, OPEX rather than CAPEX, is the default in public clouds. If you use more [compute](Azure-Implement-Compute), or other resources, this quarter, you pay more. If you use less, you pay less. This is called consumption-based pricing.

## Why is This Expensive?
Because the customer gets to use OPEX, but the cloud provider is still using CAPEX. If you're a cloud customer, you can have as much of any resource as you want, whenever you want it -- but if you're a cloud provider, you have to buy the server arrays, the disk shelves, the network hardware, that give your customers this flexibility.

So, the cloud provider has to price in the uncertainty they face, across all their various customers. And this makes for high rates.

## What are the Alternatives?
If you offer a cloud provider a firm commitment, a guarantee that you'll spend a certain amount of OPEX money for certain resources, you've made the provider's life much easier. You've given them a guarantee that they can buy certain equipment, operate it for certain amounts of time, and not have it go to waste.

In exchange for this guarantee, the cloud provider will give you a discount. Three of these discounts are on the AZ-900, discussed in [their own article](Azure-MgmtGov-CostManagement-CostOptimizations).

A fourth discount, not on the AZ-900, is also worth knowing about: when you use [private endpoints](Azure-Networking-Endpoints#private-endpoint), structurally guaranteeing that your traffic will stay on the Azure [network backbone](Azure-Networking#azures-network-backbone), you can move data at [cheaper rates](Azure-Networking-Endpoints#private-endpoints-and-cost-management). Moving data within a [Region](Azure-PhysicalImplementation#Regions), through private endpoints, is free.