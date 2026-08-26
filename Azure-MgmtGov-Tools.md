# Management and Governance Tools
Azure offers the following management and governance tools. Their uses, and the differences among them, are a substantial part of the AZ-900 exam.

## Interfaces
With these tools, you can make direct [control-plane](Azure-MgmtGov-ControlAndDataPlanes#control-plane) changes to your cloud estate.

### [Azure Portal](Azure-MgmtGov-Tools-Portal)
Azure Portal is a Web GUI for managing your Azure cloud estate -- and the non-Azure parts of your estate too, if it's a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) or [multicloud](CloudPhilosophy-TypesAndEstates#multi-cloud) and [Azure Arc](Azure-MgmtGov-Tools-Arc) is installed.

Everything that Azure Portal does can be done elsewhere, through [command lines and SDKs](Azure-MgmtGov-Tools-AdminTools), but Azure Portal provides a convenient, visual landing page and operational hub.

### [Administrative Tools](Azure-MgmtGov-Tools-AdminTools)
These command-line tools and SDKs are mainly used to automate Azure tasks. Batch files and other code can easily generate command-line tasks, or make calls to SDKs. The changes are also easy to log and audit.

### [Mobile App](Azure-MgmtGov-Tools-MobileApp)
A mobile app that lets an administrator monitor and manage an Azure estate from a mobile device.

## Guidance
With these tools, Azure automatically analyzes your estate, and recommends courses of action. Advisor recommends improvements; Service Health warns of possible hazards.

### [Azure Advisor](Azure-MgmtGov-Tools-Advisor)
A standalone, observational service accessible from [Azure Portal](Azure-MgmtGov-Tools-Portal), which offers recommendations for optimizing your cloud estate.

### [Azure Service Health](Azure-MgmtGov-Tools-ServiceHealth)
Azure Service Health and its child products monitor the status of your cloud estate, and that of the Azure cloud itself. They have some modest UI elements, integrated with [Azure Portal](Azure-MgmtGov-Tools-Portal), but they can't make changes to your estate on their own.

## Engines
These tools have no user interfaces of their own, but they allow the above tools to function. (Or, in Arc's case, they extend these other tools' reach.)

Azure Monitor and ARM are also used widely under the hood, in Azure's implementation of itself.

### [Azure Monitor](Azure-MgmtGov-Tools-Monitor)
Azure Monitor is better thought of as a small platform than a product. It has no UI of its own, but it's a vital tool under the hood.

It gathers and collates logs, passes information to [Azure Portal](Azure-MgmtGov-Tools-Portal) and other consumers, and can send e-mails and Teams messages when it sees things going wrong.

One of its sub-tools, [Autoscale](Azure-MgmtGov-Tools-Monitor#azure-autoscale), is very important for working with [VM Scale Sets](Azure-Implement-VMs-Deployment#vm-scale-sets).

### [Azure Resource Manager (ARM)](Azure-MgmtGov-ResourceManager)
ARM is the engine underneath a great deal of Azure administration. It has no UI of its own.

It's responsible for [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC) enforcement, and for creating, altering, and removing resources in your estates. Its [templates](Azure-MgmtGov-ResourceManager#templates-bicep-json) are a powerful tool, but a common source of headaches.

### [Azure Arc](Azure-MgmtGov-Tools-Arc)
Integrates Azure more closely with other parts of a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) or [multicloud](CloudPhilosophy-TypesAndEstates#multi-cloud) [estate](CloudPhilosophy-TypesAndEstates#cloud-estates).

Once Arc is set up and properly connected to the non-Azure parts of your estate, you can apply patches, run scripts, and enforce policies. You can see everything from a single dashboard. And, using [ARM](Azure-MgmtGov-ResourceManager), you can let Azure identities make changes outside of Azure.