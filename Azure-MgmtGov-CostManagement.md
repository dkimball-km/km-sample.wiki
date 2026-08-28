# Cost Management
## Overview
What does Azure cost? It depends on what you do with it -- and on how you budget it.

Microsoft is a latecomer to the cloud world, and so seeks to make Azure an appealing cloud on its own term. They seek to leverage their technical prowess to make a cloud that's better, cheaper, and faster than the competition. Azure seeks to be a cloud that organizations move into because they want to, and stay with because they're happy; not one that locks in its customers and nickel-and-dimes them to death.

### The Concept of Maintenance
Conceptually, what Cost Management helps you do is called maintenance. Whenever you provision a VM, for example, you also provision some storage and networking. Whenever you de-provision the VM, you need to release the storage and networking too, or you end up with the billing equivalent of a memory leak.

And it's a fiscal memory leak that could end at any time; poor provisioning maintenance makes for extremely unpredictable usage rates. There's even a risk of over-provisioning the cloud's data centers, if this sort of thing goes on too long at a stretch.

so Microsoft doesn't like these situations any more than their customers do. And even if they aggressively wanted to nickel-and-dime their customers, they'd still try to avoid poor-maintenance situations. Bad provisioning maintenance is a lose-lose, since when the customer catches on and fixes it, the cloud provider ends up with unnecessary hardware depreciating on their books.

Azure provides multiple tools to help its customers with maintenance tasks: [Azure Advisor](Azure-MgmtGov-Tools-Advisor), [Azure Cost Management](Azure-MgmtGov-CostManagement-CostMgmtTool), and [Azure Policy](Azure-MgmtGov-Policy), along with Resource Graph Explorer, which isn't on the AZ-900. [Azure Portal](Azure-MgmtGov-Tools-Portal) also provides warnings about budgets, sends alerts when spending spikes, and allows you to cap the amounts you pay.

## [Cost Drivers](Azure-MgmtGov-CostManagement-Drivers)
To manage costs effectively in Azure, you first have to understand [where cost comes from in a cloud estate](Azure-MgmtGov-CostManagement-Drivers).

## [Before Deployment](Azure-MgmtGov-CostManagement-BeforeDeployment)
Before deploying into the Azure cloud, you'll have [a variety of things to consider](Azure-MgmtGov-CostManagement-BeforeDeployment). The [Pricing Calculator](Azure-MgmtGov-CostManagement-BeforeDeployment#Pricing-Calculator) can give you a good sense of what the Azure cloud will cost your organization.

## [The Cost Management Tool](Azure-MgmtGov-CostManagement-CostMgmtTool)
Once you've created an Azure cloud estate, Microsoft provides [a module named Cost Management](Azure-MgmtGov-CostManagement-CostMgmtTool), which seeks to be for your budget what [Defender for Cloud](Azure-IAS-Defender) is for your security posture.

## Other Tools
[Azure Advisor](Azure-MgmtGov-Tools-Advisor) will surface [cost recommendations](Azure-MgmtGov-Tools-Advisor#cost-recommendations) among others.

[Azure Policy](Azure-MgmtGov-Policy) enforces [budgets](Azure-MgmtGov-CostManagement-CostMgmtTool#Budgets) from the [Cost Management tool](Azure-MgmtGov-CostManagement-CostMgmtTool).