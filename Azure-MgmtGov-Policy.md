# Azure Policy
Azure Policy is a [stateless](Azure-Implement-Architectures-Stateless) rules-enforcement engine that Microsoft provides as a [PaaS](CloudPhilosophy-TypesAndEstates#paas) product. It allows you to enforce standards and compliance, across your entire estate. (And not just its Azure parts, if [Azure Arc](Azure-MgmtGov-Tools-Arc) is installed.)

Azure Policy's unit of operation is the Policy Definition; these can be grouped into Policy Initiatives, which can become quite complex. When policies trigger, they take one of a variety of actions.

Policy Definitions and Initiatives are written in Web-standard plaintext JSON.

## Policy Definitions
A policy definition is two-part: a condition and an action. It's evaluated in response to a trigger.

Microsoft provides a few sample policies with every new Azure estate, including:

* Allowed Locations / Deny -- if you try to create a resource somewhere other than the list of allowed [Regions](Azure-PhysicalImplementation#Regions), Azure Policy blocks it
* Allowed Resource Type / Deny -- if a resource type isn't on the included list, Azure Policy won't let you create it
* Add a tag to Resources / Modify -- if you create a resource without a certain [tag](Azure-MgmtGov-Organization-Tagging), Azure Policy adds it and assigns the provided default value

### Triggers
Triggers are out of scope for the AZ-900, but it's useful to know that they exist. Triggers are exclusively built-in, provided by Microsoft; you can't create your own.

### Conditions
A condition is something about your cloud estate, that might or might not be true. If this condition is true when the relevant event triggers, the policy is applied.

The details of conditions are out of scope for the AZ-900. Just know that Azure Policy can examine any property of an [identity](Azure-IAS-Identity#what-is-and-isnt-an-identity) or a resource. (See below on Azure Policy's interaction with [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC).)

### Actions
Actions, like triggers, are limited to those that Microsoft provide. These include Audit, DeployIfNotExists, Modify, and Deny; the full set is outside the scope of the AZ-900.

## Initiatives
Policy Initiatives or PolicySets can take multiple policies and evaluate them together, potentially triggering quite complex tasks.

These can be things like "monitor [unencrypted](Azure-IAS-Encrypt) [SQL databases](Azure-StorageTypes-Databases-SQL) with [Defender for Cloud](Azure-IAS-Defender)," "set different maximum throughputs for [CosmosDB](Azure-StorageTypes-Databases-CosmosDB) instances based on the [resource groups](Azure-LogicalOrganization#Resource-Group) they're in," or "don't allow unreliable sources to provide [federated credentials](Azure-IAS-IdentityTools-EntraExternalIDs) for [Managed Identities](Azure-IAS-IdentityTools-EntraID#managed-identities)" (which could allow malware to move into your estate and start issuing orders).

The details of how to create an initiative are _extremely_ far outside the scope of the AZ-900. A large estate might have a full-time initiatives developer, or at least an "initiatives guy" on its DevOps team. But initiatives exist, and they're potentially extremely powerful.

## Compliance View
When you create a Policy Definition, there will often be resources created before it, which it would have affected. You can go to the Policy Compliance View in the [Azure Portal](Azure-MgmtGov-Tools-Portal), to see which resources in your estate are in compliance with your policies, and which are not. You can get the same data through the automation-friendly [Administration Tools](Azure-MgmtGov-Tools-AdminTools).

Here, "in compliance" means that, if you tried to create this resource right now, with the setup it currently has, Azure Policy would allow it. "Out of compliance" means that you couldn't create it: one or more of the Azure Policy rules currently being enforced would block it.

This view can be used to find changes to make in your estate. It can also be used to debug your compliance policies, but if you take that approach, it's important to limit a policy to testbed resources until you're sure that it's doing what you want.

## Policies and [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC)
Azure Policy has an identity, and therefore can be limited by [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC). It must be given permissions, if it's to make any changes to resources.

But once in place, Azure Policy offers more fine-grained control than RBAC does. It can prevent actions that would otherwise be permitted by RBAC, but that don't make sense for your estate.

## Policies and [Resource Locks](Azure-MgmtGov-ResourceManager-Locks)
[Resource Locks](Azure-MgmtGov-ResourceManager-Locks), in [Resource Manager](Azure-MgmtGov-ResourceManager), are a much more absolute solution than Azure Policy: when a lock is in place, a given action can never be taken. If you find yourself with a similarly absolute Azure Policy, try making it a Resource Lock instead.

Azure Policy will always respect Resource Locks.