# Resource Manager (ARM)
Azure Resource Manager (ARM) is Azure's deployment engine. It accepts requests from any Azure tool or API, allowing you to create, update, and delete resources in a cloud estate.

## In Setup and Running
When you set up a cloud estate, and when you add or remove or reconfigure resources once it's up and running, Resource Manager does this work under the hood.

While the estate is running, ARM also scales [VM Scale Sets](Azure-Implement-VMs-Deployment#vm-scale-sets).

It's also involved in setting up [Container Apps](Azure-Implement-Native-Containers#azure-container-apps-aca) and [Kubernetes (AKS)](Azure-Implement-Native-Containers#azure-kubernetes-services-aks) instances. ARM continues to have some involvement with Kubernetes instances after they're set up, but this is outside the scope of the AZ-900. It doesn't have similar involvement with Container Apps once they've been set up.

## Nomenclature
"Resource Manager" is the more discoverable term, but Microsoft's documentation tends to use "ARM." Source code and Azure configuration materials also prefer "ARM" over "Resource Manager" as a name, and experienced Azure developers and administrators will likewise use "ARM."

Job postings for Azure will assume that you know that ARM and Resource Manager are the same thing. So will the error messages that Azure generates. And so will ARM templates, which are a common source of trouble in Azure estates.

This article will use both terms interchangeably.

## No UI
ARM doesn't have a UI of its own. It accepts tasks from human administrators through [Azure Portal](Azure-MgmtGov-Tools-Portal) and the [Azure command line tools](Azure-MgmtGov-Tools-AdminTools)

It also accepts tasks from other services, especially [VM Scale Sets](Azure-Implement-VMs-Deployment#vm-scale-sets). As noted above, it also has some involvement with running [Kubernetes (AKS)](Azure-Implement-Native-Containers#azure-kubernetes-services-aks) instances, in a way that's outside the AZ-900's scope. It doesn't have that ongoing involvement with [Container Apps](Azure-Implement-Native-Containers#azure-container-apps-aca).

## Templates, Bicep, JSON
Most deployment done through ARM is done through templates. Microsoft recommends writing these templates in its purpose-built Bicep language. You can use standard [JSON](https://en.wikipedia.org/wiki/JSON) instead, but the JSON version of a Bicep template is much longer and more verbose. The details are out of scope for the AZ-900.

## [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC) Enforcement
In addition to creating, editing, and deleting resources, Resource Manager enforces [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC) roles and permissions in the [Control Plane](Azure-MgmtGov-ControlAndDataPlanes#control-plane).

## [Resource Locks](Azure-MgmtGov-ResourceManager-Locks)
ARM's locks are tricky to work with, and have several pitfalls that the AZ-900 enjoys testing. As such, they have [their own article.](Azure-MgmtGov-ResourceManager-Locks).