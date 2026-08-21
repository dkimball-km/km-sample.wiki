# Isolation and Segmentation
Azure Virtual Network lets you create multiple [virtual networks (VNets)](Azure-Networking-VNet) isolated from each other. Each VNet has its own private IP address range.

## Implementing Isolation and Segmentation
[Subnets](Azure-Networking-Subnets) are a key part of how you implement Isolation and Segmentation. But they're also important to many other aspects of Azure [networking](Azure-Networking) and [security](Azure-IAS), enough that they're discussed in [their own article](Azure-Networking-Subnets).

[Network Security Groups](Azure-Networking-Filtering#network-security-groups) are also important for Isolation and Segmentation.

[Endpoints](Azure-Networking-Endpoints), especially [private endpoints](Azure-Networking-Endpoints#private-endpoint), help to achieve Isolationa nd Segmentation as well.

## Isolation, Segmentation, NICs, and Other Services
If an Azure service has a (virtual) NIC, that NIC exists within one and only one VNet. VMs, VM Scale Sets, AKS Nodes, and App Service Environments have NICs.

Many Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) services -- like [Blob Storage](Azure-StorageTypes-Blobs), [SQL databases](Azure-StorageTypes-Databases-SQL), [Cosmos DB](Azure-StorageTypes-Databases-CosmosDB), [Functions](Azure-Implement-Native-Functions), and [Key Vault](Azure-IAS-Encrpyt-KeyManagement#KeyVault) -- do not have NICs. These services can be given [Private](Azure-Networking-Endpoints#private-endpoint) [endpoints](Azure-Networking-Endpoints) in one or more subnets; or the subnets can connect to an existing [service endpoint](Azure-Networking-Endpoints#service-endpoint).