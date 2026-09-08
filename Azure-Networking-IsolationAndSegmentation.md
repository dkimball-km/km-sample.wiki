# Isolation and Segmentation
The most basic form of security is to not have something present in the place where an attacker might be. In [Azure security](Azure-IAS), this is called Isolation and Segmentation.

Isolation and Segmentation also helps you organize your network, in the same way that a hierarchy of folders helps you to organize your files; it's a part of [networking](Azure-Networking) as well as security.

## Advantages, Disadvantages, Design
When an attacker has broken in to one VNet or [subnet](Azure-Networking-Subnets), and the asset they're trying to compromise is in a different one, they can't access and compromise that resource. This is the advantage of Isolation and Segmentation.

When a legitimate user has logged in to one VNet or [subnet](Azure-Networking-Subnets), and they need a resource in a different subnet to do their job, they can't do their job. This is the disadvantage.

And so, like most aspects of [Azure security](Azure-IAS), Isolation and Segmentation creates a tradeoff between security and usability. The optimal Isolation and Segmentation design is one where each subnet contains what a given category of [identities](Azure-IAS-Identity#what-is-and-isnt-an-identity) need to do their jobs, and neither more nor less than that.

## Implementing Isolation and Segmentation
Azure allows you to create multiple [virtual networks (VNets)](Azure-Networking-VNets) isolated from each other, and one or more [subnets](Azure-Networking-Subnets) within each. Each VNet has its own private IP address range.

[Network Security Groups](Azure-Networking-Filtering#network-security-groups) can help to implement Isolation and Segmentation, by limiting access when multiple areas of work need to share a subnet.

Azure provides [private endpoints](Azure-Networking-Endpoints#private-endpoint) for some services. When using these, you can add a private endpoint for a given resource to as many subnets as you like, and the endpoints will all point back to that resource. These are the most secure type of [endpoint](Azure-Networking-Endpoints) available, but not every service supports them, and not every team uses them.

Azure also provides the older [service endpoints](Azure-Networking-Endpoints#service-endpoint). These allow multiple subnets to access the same resource over HTTPS; the network traffic leaves your cloud estate, but it stays on the Azure backbone rather than going out into the public Internet. You'll see a lot of service endpoints in the wild, and while slightly less secure than private ones, they remain very secure.

[Storage resources](Azure-StorageTypes) almost always support private and service endpoints, but some other services support them too: [Functions](Azure-Implement-Native-Functions) and [Key Vault](Azure-IAS-Encrypt-KeyManagement#KeyVault), for example.

If an Azure service has a (virtual) [NIC](Azure-Networking-VNets#nics), that NIC exists within one and only one VNet. Most [compute](Azure-Implement-Compute) resources, like [VMs](Azure-Implement-VMs), [VM Scale Sets](Azure-Implement-VMs-Deployment#vm-scale-sets), [AKS Nodes](Azure-Implement-Native-Containers#azure-kubernetes-services-aks), and [App Service Environments](Azure-Implement-Native#azure-web-apps-app-services), have NICs.