# Before Deployment
All of Azure's [drivers of cost](Azure-MgmtGov-CostManagement-Drivers) have an element in common: your estate's software architecture. A good architecture makes for a cheap, efficient cloud estate; a bad architecture makes for an expensive one.

So, to make sure that you have an efficient cloud estate, you'll want to begin with a paper design. You'll need to make decisions on each of the following subjects, in roughly the order laid out below.

## [Region](Azure-PhysicalImplementation#Regions) Choice
Different features are priced differently between Azure [Regions](Azure-PhysicalImplementation#Regions), and not all features are available everywhere.

You'll want a Region that's close to your employees and customers; that's cheap to operate in; and that has all the features you need. Sometimes this is obvious, but sometimes you'll face tricky choices.

You'll also need to keep something else in mind: transferring data from one Region to another isn't free, and the Region of origin determines the cost of transfer. Private endpoints can make Region-to-Region traffic [much cheaper](Azure-Networking-Endpoints#private-endpoints-and-cost-management), but not as cheap as putting your data in the right Region to begin with.

## Compute
This is one of the biggest drivers of cost in most estates.

### Workload Classification
Your estate will have multiple kinds of work being done. Even if you're a two-sided marketplace, you'll have storefront data to serve, funds to collect, funds to send out, and tax and accounting records to generate. Each of these will have different constraints.

Which workloads will be stateful, and which ones stateless? Which ones can tolerate high latency? Which are mission-critical, and which are not?

### Right-Sizing Compute
Different compute resources are good for different purposes; and they don't just have different prices, they have different shapes of price. Putting a workload in the right compute resource with 64 cores and 256 GB of RAM, can be cheaper than putting it in the wrong resource with 4 cores and 16GB.

* Your [microservices](Azure-Implement-Architectures-Microservices) probably belong in [containers](Azure-Implement-Native-Containers), especially if you successfully made them [stateless](Azure-Implement-Architectures-Stateless) and thus [parallelizable](Azure-Implement-Architectures-ParallelismConcurrency). So do "bursty" workloads, which have to scale up and down frequently. [VM Scale Sets](Azure-Implement-VMs-Deployment#vm-scale-sets) are a bit less efficient, but if you have a bursty workload that can only run on a VM, they're exactly what you're looking for.
    * (This isn't on the AZ-900, but [Container Apps](Azure-Implement-Native-Containers#azure-container-apps-aca) and [Kubenetes](Azure-Implement-Native-Containers#azure-kubernetes-services-aks) use VM scale sets under the hood.)
* Overnight batch jobs belong in cheap, efficient [spot VMs](Azure-Implement-Native#azure-batch-processing), even if you could run them in containers.
* Long-running processes with predictable CPU utilization belong in single [VMs](Azure-Implement-VMs), with a [Reservation](Azure-MgmtGov-CostManagement-CostOptimizations#Reservations) or a [Savings Plan](Azure-MgmtGov-CostManagement-CostOptimizations#Savings-Plans).
* Small, one-time tasks, like CI/CD steps or compiling source code, belong in individual [container instances](Azure-Implement-Native-Containers#azure-container-instances-aci).
* [Network virtual appliances](Azure-Implement-VMs#network-virtual-appliances) are VM-only, and you'll need a suite of them for each VNet.
* [Functions](Azure-Implement-Native-Functions) are extremely efficient when you can use them.
* [Logic Apps](Azure-Integration-LogicApps), efficient and mildly programmable, are likely to have a significant place if you do your paper design carefully.

## Storage
Storage can be cheap for what it gives you. But you need to choose the right [disk tier](Azure-StorageTypes-Disks#tiers-of-disk) [redundancy tier](Azure-Storage-RedundancyTiers), and [storage tier](Azure-StorageTypes-Blobs#tiers).

And don't forget your [lifecycle management](Azure-StorageTypes-Blobs#storage-lifecycle-management). You need to know what parts of your data needs to be stored at what tier, and how that tier changes over time. You also need to know what data you can safely delete; and you need to delete it when you can. If you store startup logs from six years ago in Hot Storage on an SSD backed up in RA-GZRS, you'll be paying through the nose for no reason.

## Networking
Think about how you're going deliver data from your estate to customers; remember that sending data into the Azure cloud is free, but [sending it back out is not](Azure-MgmtGov-CostManagement-Drivers#network-traffic). [Front Door](Azure-Networking-Performance-FrontDoor) can help with these bills.

[Private endpoints](Azure-Networking-Endpoints#private-endpoint) can make a lot of your network traffic [much cheaper](Azure-Networking-Endpoints#private-endpoints-and-cost-management), by avoiding public egress charges. Private endpoints make life easier for Azure's underlying software, and Microsoft compensates you for that with a lower price.

Think about how you'll configure your [VNets](Azure-Networking-VNets). Try to place related tasks within the same Region and VNet, rather than [peering](Azure-Networking-Connectivity#vnet-peering) them -- or, especially, putting them outside the Azure cloud. Remember that VNets can talk to each other through [private endpoints](Azure-Networking-Endpoints#private-endpoint) to shared [storage resources](Azure-StorageTypes), as well as through peering.

Be careful about how many messages your microservices send and receive, especially when they're communicating with something outside the Azure cloud.

## SLAs
[Nines](CloudPhilosophy-Benefits-HighAvailabilityAndScalability#what-are-nines) are expensive. Even if your estate as a whole is committed to four nines, are there parts of it that can be made less rigorous?

If you're a hospital network, your doctors always need access to their notes, but your billing service can tolerate an hour of interruption here and there. Your tax receipts from 30 years ago can be kept in [archived storage](Azure-StorageTypes-Blobs#archived-storage). Logs from a successful boot sequence from six months ago can be deleted outright.

## [Tagging](Azure-MgmtGov-Organization-Tagging) and Organization
Design your estate on paper, and assign [tags](Azure-MgmtGov-Organization-Tagging) to it, _before_ creating anything in Azure itself. Create tags that support cost analysis, and enforce them with [Azure Policy](Azure-MgmtGov-Policy).

And make sure that your [resource groups](Azure-LogicalOrganization#Resource-Groups) make sense. It's easy to see where your money's going when resources are grouped by workload or environment. If they're grouped by user or department, it'll be much harder to see what's going on.

## [Using Discounts](Azure-MgmtGov-CostManagement-CostOptimizations)
Plan for [cost optimizations](Azure-MgmtGov-CostManagement-CostOptimizations) during your paper design; don't re-engineer your estate to seek these optimizations once it's already up and running. Reservations, Savings Plans, spot pricing, and other benefits (that are outside the AZ-900's scope) can bring a great deal of benefit.

## Pricing Calculator
Once everything else is done, and your paper estate architecture is in place, you can use Microsoft's [Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/) tool to see the likely cost of your estate, in a wide range of situations.

But don't start here! You're not looking to get a certain amount of hardware and see what you can do with it; you want to first find the tasks your organization needs to perform, and then look for the least hardware that can accomplish these tasks. Starting with Pricing Calculator puts the cart before the horse.

You can also use the Pricing Calculator once you're in production, if you want more details on what [Microsoft Cost Management](Azure-MgmtGov-CostManagement-CostMgmtTool) and the [Azure Advisor](Azure-MgmtGov-Tools-Advisor#cost-recommendations) are telling you.