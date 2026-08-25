# Azure DNS
A [PaaS](CloudPhilosophy-TypesAndEstates#paas) service that provides standard DNS name resolution for your cloud estate, through Microsoft Azure infrastructure.

When you use Azure DNS, you're using the same DNS resolution equipment -- software and hardware alike -- that Microsoft itself uses for the Azure cloud. You can count on low latency, using [anycast networking](https://en.wikipedia.org/wiki/Anycast): whichever healthy DNS server is lowest-latency from your location, is the one that will reply to you.

## Scope of Use
You can use Azure DNS for non-Azure resources in a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) or [multicloud](CloudPhilosophy-TypesAndEstates#multi-cloud) estate, as well as for resources inside the Azure Cloud.

Unlike general-purpose [DNS resolvers](https://en.wikipedia.org/wiki/Domain_Name_System#DNS_resolvers), Azure DNS doesn't query other DNS servers for information it doesn't know itself -- it doesn't initiate recursive queries. It returns information about your estate, but returns an NXDOMAIN error ("Non-Existent Domain") for any other query.

## [Resource Manager](Azure-MgmtGov-ResourceManager)
Azure DNS uses [Azure Resource Manager](Azure-MgmtGov-ResourceManager), which in turn provides [role-based access control (Azure RBAC)](Azure-IAS-IntraNetworkSecurity-RBAC), activity logs, and [resource locks](Azure-MgmtGov-ResourceManager#Resource-Locks).

Azure DNS is integrated into the [Azure Portal](Azure-MgmtGov-Tools-Portal), and uses the same credentials, support contracts, billing, and sofware-management tools as the rest of your Azure services. You can use [standard Azure APIs and SDKs](Azure-MgmtGov-Tools-AdminTools), including [PowerShell](Azure-MgmtGov-Tools-AdminTools#PowerShell) and [the Azure CLI](Azure-MgmtGov-Tools-AdminTools#Azure-CLI), to manage Azure DNS.

## Intra-[VNet](Azure-Networking-VNets) Use
Azure DNS supports private DNS domains, which let you use custom domain names within your private [VNets](Azure-Networking-VNets), even if they overlap with names that someone else uses on the wider Internet.

## Alias Record Sets
Azure DNS supports alias record sets, which provide DNS records that point to a specified Azure resource, and return whichever IP address it happens to be using at the moment.

Some Azure resources, like [App Services](Azure-Implement-Native#azure-web-apps-app-services) and [Traffic Manager](Azure-Networking-Performance-TrafficManager), will change their IP address from time to time. If you were using a normal DNS alias, you'd have to update your DNS every time the IP changed. With an alias record set, Azure DNS automatically updates the IP address every time the resource changes it. The DNS entry follows the Azure resource, wherever it goes.

## Acquiring a Domain Name
You can't buy a domain name with Azure DNS.

You need to either use the subdomain IP addresses that Microsoft provides, as part of [networking](Azure-Networking-Endpoints) and [storage](Azure-Storage-Endpoints) endpoints; or else to buy a domain name through a third-party registrar.

But once you have a domain name, Azure DNS can host it.