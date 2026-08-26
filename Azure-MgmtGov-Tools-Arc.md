# Azure Arc
Azure Arc is used in [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) and [multicloud](CloudPhilosophy-TypesAndEstates#multi-cloud) [estates](CloudPhilosophy-TypesAndEstates#cloud-estates).

It allows you to use Azure [management and governance tools](Azure-MgmtGov), especially [Azure Portal](Azure-MgmtGov-Tools-Portal), to manage all assets in your estate -- including those in another [public cloud](CloudPhilosophy-TypesAndEstates#public-cloud), those in a [private cloud](CloudPhilosophy-TypesAndEstates#private-cloud) in your data centers, and those in your data centers and not (yet?) in a cloud at all.

It has four domains of responsibility:

## Management
Arc can install extensions, push configuration files, run scripts, and apply patches -- not just in Azure, but across all clouds. You can use [Log Analytics](Azure-MgmtGov-Tools-Monitor#log-analytics) and other Azure tools even on non-Azure systems.

## Governance
Arc governance allows you to see all your estate's resources in one place; to know who owns what; to see where resources are deployed. This makes it easier to catch configuration drift, and standardize configurations.

And if you change the rules or add a new rule, the updated rules are enforced everywhere, just as the previous ones were.

## Identity
Azure Arc can let identities in your system make changes to resources outside Azure.

Arc assigns a [Managed Identity](Azure-IAS-IdentityTools-EntraID#managed-identities) to every non-Azure resource that it connects to. You can then use [Entra ID](Azure-IAS-IdentityTools-EntraID) to grant [RBAC](Azure-IAS-IntranetworkSecurity-RBAC) roles to identities in Entra ID, allowing them to interact with those resources -- without going through the resources' home identity systems.

Arc doesn't support fully federated identities. Entra ID remains the source of truth for Azure; Amazon's identity management system remains the source of truth for AWS. But Azure does support [External Identities](Azure-IAS-IdentityTools-EntraExternalIDs), and other clouds support comparable logic, so identities can be synchronized quite closely.

## Policy
Arc policy lets you take the rules that you enforce in the Azure part of your estate, and enforce them everywhere. Among many other policies, you can specify that all [storage accounts](Azure-StorageTypes) must be [encrypted](Azure-IAS-Encrypt), block certain IPs with your [firewalls](Azure-Networking-Filtering#azure-firewall), or set maximum sizes of [VMs](Azure-Implement-VMs).

And you can enforce [tagging](Azure-MgmtGov-Organization-Tagging) rules. These don't do anything in themselves, but they make the estate more legible, and make other policies easier to enforce. See that article for details.