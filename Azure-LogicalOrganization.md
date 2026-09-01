# Logical Organization of the Azure Cloud
From largest to smallest, an Azure cloud estate's logical or symbolic organization structure is:
* Management Groups
* Subscriptions
* Resource Groups
* Resources

Resources are individual [compute modules](Azure-Implement-VMs) of whatever sort, along with [storage resources](Azure-StorageTypes), [virtual networks (VNets)](Azure-Networking-VNets), and whatever else you can create. Resource Groups are their logical groupings and containers. Subscriptions are boundaries for both billing and access; a single organization might have multiple subscriptions. And Management Groups are top-level governance; an organization will normally have one top-level Management Group, but might have many nested Management Groups beneath.

## Individual Elements
### Management Group
Management Groups each hold one or more Subscriptions and/or subordinate Management Groups. The vast majority of cloud estates will have a single top-level Management Group, and any number of children. Settings at a given Management Group propagate downwards automatically, to all of their children.

Management Groups can be nested up to six layers deep below the parent, and any number of Management Groups can be present at each layer. You're limited to 10,000 Management Groups in a hierarchy; one of them must be the top-level parent.

A Management Group can hold a mix of Subscriptions and child Management Groups, but great care should be used in this case.

Management Groups, combined with the enforceable metadata available in Azure, can be used to enforce quite complex policies, like "all production [VMs](Azure-Implement-VMs) must be located in the US West Coast [Region](Azure-PhysicalImplementation#regions)," or "no single VM in the Accounting department may use more than 64 GB of RAM."

Management Groups can streamline granting and denying access. Grant permissions (through [Azure RBAC](Azure-IAS-IntraNetworkSecurity-RBAC)) to an [identity](Azure-IAS-Identity#what-is-and-isnt-an-identity) for a Management Group, and they get the same permissions for everything under the group.

### Subscription
Subscriptions contain multiple Resource Groups. They're fundamentally about non-software tasks: about management, billing, compliance, and the like.

Subscriptions are the default unit of access control, but [Azure RBAC (Role-Based Access Control)](Azure-IAS-IntraNetworkSecurity-RBAC) can be configured at the Subscription, Resource Group, or Resource level. Applying RBAC at the Subscription level is common -- a clean, easy choice -- but Resource Group-level RBAC is also used. (A single Subscription can only be under one Management Group, but other Management Groups can have access to it through RBAC.)

Subscriptions can be given different spending limits for provisioning cloud resources to themselves: a tradeoff between performance predictability and cost predictability, as discussed in the [Reliability and Predictability](CloudPhilosophy-Benefits-ReliabilityAndPredictability#predictability) cloud benefit.

To use Azure, you must have at least one Subscription. An account can have multiple Subscriptions; multiple accounts can access the same Subscription. Billing is done at the Subscription level, not the Account level, which is why Azure doesn't care how many Accounts are using one Subscription.

Large companies often have hundreds of subscriptions; Microsoft itself has tens of thousands.

#### Subscriptions in Billing and Access
Subscriptions are both billing boundaries and access boundaries.

Billing boundary means that billing is done at the subscription level; budgets and alerts are set per-subscription; and compute credits are allocated to subscriptions. Management tools alerting about high spending, will flag a particular subscription as generating it.

Access boundaries: a developer might have the Development subscription but not the Production one; Compliance might have access to regulated subscriptions; only SREs (Site Reliability Engineers) are likely to have access to the Prod subscription.

### Resource Group
Resource Groups are containers into which Resources are placed; a resource is always part of a Resource Group. A Resource Group always has a [Region](Azure-PhysicalImplementation#regions), where its metadata is stored. Once created, Resource Groups can't be renamed.

Deleting a Resource Group, or applying a permission to a Resource Group, also applies the same effect to every Resource within the Resource Group.

A Resource belongs to only one Resource Group, but can be moved from one Resource Group to another freely. A Resource Group can contain Resources of any and all kinds.

Resource Groups can't be nested.

A scratchpad test environment might be created as a Resource Group, and then deleted once the test was complete.

### Resource
A Resource is anything that can be created, provisioned, or deployed; [compute](Azure-Implement-Compute), [storage](Azure-StorageTypes), and [networking](Azure-Networking) are categories of resource, each with many specific types.

Most Resources can be created in any [Region](Azure-PhysicalImplementation#regions), and then assigned to a Resource Group in any Region, whether their own or any other. A smaller number of Resources must be created in the same Region as particular other Resources in their Resource Group; these tend to be strongly networking-related ones. And some resources, like [Azure DNS](Azure-Networking-DNS) or [Traffic Manager](Azure-Networking-Performance-TrafficManager), are global, and don't have a Region at all.

## Subscription Structure
A complex company will often have a large number of small subscriptions, each embodying some combination of department or team + compliance requirements + workload + department.

For example, imagine a company called Toysiemens, which has three departments which actively develop software: Factory Automation (no regulatory environment, although this doesn't mean that they don't test their robots for safety!), European Missiles (German and EU regulations), and American Health Insurance (HIPAA). (The real Siemens makes X-ray machines and other complex medical devices for the US healthcare market, so their medical devices do need to be HIPAA friendly, but I don't think they do anything directly under HIPAA themselves. But Toysiemens is a different company.)

They also need to do three non-differentiating tasks, CRM, HR, and Accounting. (Real Siemens needs to do many more than just these three.)

So when and if Toysiemens and all companies that it buys software from are settled in to the Azure cloud, we'd end up with a large number of Subscriptions, in a chart something like this. For brevity, I'll use MG for Management Group and SC for Subscription:

* MG Toysiemens:
    * MG Europe:
        * MG Factory Automation:
            * SC Production
            * SC Staging
            * SC Development
            * SC Sandbox
        * MG European Missiles, under European Compliance:
            * SC Production
            * SC Staging
            * SC Development
            * SC Sandbox
        * MG CRM:
            * SC (hypothetical Salesforce counterpart that lives in the Azure cloud), SaaS
        * MG HR:
            * SC (HR software), SaaS
        * MG Accounting:
            * SC (Accounting software), SaaS
    * MG United States:
        * MG American Health Insurance, under US HIPAA Compliance:
            * SC Production
            * SC Staging
            * SC Development
            * SC Sandbox
    * MG Compliance Software Development:
        * SC Production
        * SC Staging
        * SC Development
        * SC Sandbox
    * MG Compliance

MG Compliance has [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC) read access to SC European Missiles Production and SC American Health Insurance Production, and has user access to SC Compliance Software Development's Production environment. But these aren't Subscriptions, and won't appear in a hierarchy like this.

If Toysiemens switches to [microservices](Azure-Implement-Architectures-Microservices), they're going to have even more subscriptions, as each team creates its own Prod, Dev, Test, Sandbox, and Perf (where "Perf" is Performance Testing).