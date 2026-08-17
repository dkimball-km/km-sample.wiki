# Isolation and Segmentation
Azure Virtual Network lets you create multiple [virtual networks (VNets)](Azure-Networking-VNet) isolated from each other. Each VNet has its own private IP address range.

If an Azure service has a (virtual) NIC, that NIC exists within one and only one VNet. VMs, VM Scale Sets, AKS Nodes, and App Service Environments have NICs.

Many Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) services -- like [Blob Storage](Azure-StorageTypes-Blobs), [SQL databases](Azure-StorageTypes-Databases-SQL), [Cosmos DB](Azure-StorageTypes-Databases-CosmosDB), [Functions](Azure-Implement-Native-Functions), and [Key Vault](Azure-IAS-Encrpyt-KeyManagement#KeyVault) -- do not have NICs; but they can have one or more [Private](Azure-Networking-Endpoints#private-endpoint) or [Service](Azure-Networking-Endpoints#service-endpoint) [Endpoints](Azure-Networking-Endpoints).

[Subnets](Azure-Networking-Subnets) are a key part of how you implement Isolation and Segmentation. But they're also important to many other aspects of Azure [networking](Azure-Networking) and [security](Azure-IAS), enough that they're discussed in [their own article](Azure-Networking-Subnets).