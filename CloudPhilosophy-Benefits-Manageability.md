# Manageability
"Manageability" means utilizing cloud resources efficiently and predictably -- especially [compute](Azure-Implement-Compute), which is typically the most expensive resource.

Manageability differs from all three of the other pillars, since it doesn't involve design choices or cost-benefit tradeoffs. Rather, manageability is about implementing your decisions from the other three pillars as efficiently as possible. It's the DevOps or sysadmin side of the cloud.

In the following text, a "Compute Instance" is anything that provides [compute](Azure-Implement-Compute). The most familiar sort of Compute Instance is a [VM](Azure-Implement-VMs), but there are other kinds as well, discussed in [Native Azure Compute](Azure-Implement-Native).

# Subtasks
## Autoscaling
Autoscaling is about implementing elasticity: automatically adding more Compute Instances when needed, and removing them when no longer needed. It's one of the core benefits of any cloud.

Azure primarily implements autoscaling through [Azure Autoscale](Azure-MgmtGov-Tools-Monitor#azure-autoscale). (Part of Microsoft's cloud philosophy is to provide clear, obvious, unimaginative names, that make it easy to see at a glance what's going on.)

## Deploying Compute Instances
Here one uses preconfigured templates, whether turnkey solutions provided by the cloud provider, or custom ones set up by the user. (And saved before they're used! No one's manually entering configuration data as they create new Compute Instances.)

To deploy compute instances, Azure provides [ARM templates](Azure-MgmtGov-ResourceManager#templates-bicep-json), along with other options outside the scope of the AZ-900. These are all forms of Infrastructure as Code (IaC), which Azure also uses for some [Governance](CloudPhilosophy-Benefits-SecurityAndGovernance#governance) tasks -- especially [compliance](CloudPhilosophy-Benefits-SecurityAndGovernance#regulatory-compliance), repeatability, and disaster recovery.

Deploying new Compute Instances is a form of [horizontal scaling](CloudPhilosophy-Benefits-HighAvailabilityAndScalability#horizontal).

## Monitoring Health of Compute Instances
A Compute Instance can fail in various ways:
* The OS freezes
* The application crashes
* The Compute Instance's disk becomes corrupted
* Physical hardware issues affect the Compute Instance
* The Compute Instance ceases to respond to the cloud's oversight tools -- whether by becoming too slow, or for any other reason

In all of these cases, there are multiple possible actions:
* Remove the Compute Instance as a load-balancing destination until it catches up
* Restart it
* Delete it and spin up a new one
* Create new Compute Instances as load-balancing destinations

This can't help but feel a little dystopian, but remember that a Compute Instance isn't a person. Shutting off a failing Compute Instance is like abandoning a distracting train of thought, rather than firing a worker.

A system with robust health monitoring is called self-healing; and self-healing systems are a core cloud design principle.

Azure's tools for health monitoring and Compute Instance replacement include:
* [Azure Service Health](Azure-MgmtGov-Tools-ServiceHealth), which monitors Compute Instances (and other situations, up to and including Reliability issues with regions), but doesn't directly replace them
* [Azure Monitor](Azure-MgmtGov-Tools-Monitor)
    * Monitors platform-level resource utilization by default
    * Can be configured to monitor Compute Instances or receive alerts from Azure Service Health
* [VM Scale Sets](Azure-Implement-VMs-Deployment#vm-scale-sets)
* [Azure VMWare Solution (AVS)](Azure-Implement-AVS)
* [Azure Autoscale](Azure-MgmtGov-Tools-Monitor#azure-autoscale)
* [Load Balancer](Azure-Networking-Performance-LoadBalancer) (which sends out health probes)

## Alerts
[Azure Monitor](Azure-MgmtGov-Tools-Monitor) provides warnings out of the box for the following:
* CPU utilization
* Memory utilization
* Growing or stuck [queue](Azure-StorageTypes-Queues) lengths
* Request failures
* Possible security risks
* Compute Instance health

Beyond these, custom metrics can be set up and reported on.

## Kinds of Management Tools
Azure provides:
* [Azure Portal](Azure-MgmtGov-Tools-Portal), a visual-management UI, provided through a Web portal.
* [Azure Cloud Shell](Azure-MgmtGov-Tools-AdminTools), a browser-based terminal in Azure Portal which lets you run Azure CLI or Azure PowerShell. It includes Git, Terraform, and Bicep, among other preinstalled tools.
* [Azure CLI](Azure-MgmtGov-Tools-AdminTools), a command-line interface (CLI).
* [Azure PowerShell](Azure-MgmtGov-Tools-AdminTools), which provides PowerShell scripting and automation. It's available through Cloud Shell in the Azure Portal, but it's conceptually different from Azure CLI, reflecting the long-standing split in Windows between the DOS-like CLI and the PowerShell environment.
* [Azure Resource Manager (ARM)](Azure-MgmtGov-ResourceManager), which provides REST APIs. Azure Portal, CLI, Powershell, and two other management-adjacent tools -- Terraform and Bicep -- all using ARM REST APIs. A DevOps or SRE team is also likely to use these APIs heavily.

Azure CLI and Azure PowerShell can both be run locally by installing "az" modules for their respective parent shells; or they can be run through Azure Cloud Shell.

Additionally, [Logic Apps](Azure-Integration-LogicApps), [Functions](Azure-Implement-Native-Functions), and Automation Accounts can be set up to monitor your cloud estate, react to events in it, and so automatically make changes that you'd otherwise have to make manually with one of these tools.

# Who Handles Manageability?
There's generally a dedicated team responsible for these tasks, called DevOps or SRE (Site Reliability Engineering). They will often build scripts, batchfiles, and simple software, using CLI and API management tools.