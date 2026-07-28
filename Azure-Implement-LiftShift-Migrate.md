# Azure Migrate
Azure Migrate is Microsoft's turn-key tool -- or as near to turn-key as possible -- for [Lift-and-Shift](Azure-Implement-LiftShift) migrations, moving an existing estate into the Azure cloud. Under the hood, it's built out of a wide variety of other Azure tools, but it exists to provide a single front-end for them.

It's particularly optimized for estates currently using [VMs](Azure-Implement-VMs); it handles VMs, appplications, databases, and files, all from a single landing point.

It's not entirely turn-key, but it's as close as they can get it, and it's been refined through many successful conversions. It can handle most situations straightforwardly, and can save time and trouble even in the most unusual ones.

Azure Migrate is also not aggressive. If you decide that the right solution is a [hybrid estate](CloudPhilosophy-TypesAndEstates#hybrid-cloud), with parts of your estate moving into the Azure cloud and others staying out, it will help you achieve that goal. And its powerful discovery tools will benefit you even if you decide not to migrate into the Azure cloud at all.

This reflects Microsoft's philosophy with the Azure cloud in general: to be generous; to avoid nickle-and-diming; to get organizations to move into the Azure cloud and stay there because they want to, not because it's too much trouble to get back out. As a latecomer to the cloud world, this is the only strategy Microsoft has available; but as an organization with deep technical mastery, it's a strategy they can pull off.

## Operations
### Discovery
Azure Migrate begins with an analysis of your existing not-yet-cloud estate, discovering connections that you might not be aware of yourself.

This process of "dependency mapping" is one of Azure Migrate's biggest strengths. Stealth dependencies can exist in any estate, and are often discovered the hard way -- by migrating into a new environment and discovering that suddenly something is broken. (Or, worse yet, by migrating into a new environment and discovering a problem six months later!)

Azure Migrate can discover and prevent these problems. Its insights can be valuable even if you decide not to move into the cloud.

#### Agent-Based and Agentless Discovery
Azure Migrate supports both agent-based discovery, where it installs software of its own in your estate; and agentless, where it observes the estate from outside.

Agentless discovery can identify machines, VMs, metadata, and simple dependencies. It's enough for simpler estates, and can be done even in highly secure environments.

Agent-based discovery also identifies performance metrics, and can discover the more complex or hidden dependencies. It's the better choice for complex estates that aren't highly secure.

### Assessment
After discovery, Azure Migrate provides recommended actions for each component it can detect and understand.

It divides these actions into "Six Rs" or "6R":
* Re-host
* Refactor
* Re-architect
* Rebuild
* Replace (with an existing Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) tool)
* Retire

It can also help you plan the development of [hybrid estates](CloudPhilosophy-TypesAndEstates#hybrid-cloud), helping you to decide which workloads can be moved to the Azure cloud, and which should remain as they are. In this case, [Azure Arc](Azure-MgmtGov-Tools-Arc) will be an important tool.

### Migration
Azure Migrate then automatically handles tasks like moving [fileshares](Azure-StorageTypes-Files), [general data](Azure-Storage-Migration), and [VMs](Azure-Implement-LiftShift) into the Azure cloud.

### Post-Migration Guidance
And once in the cloud, Azure Migrate steers you towards Azure's robust [cost management tools](Azure-MgmtGov-CostManagement), and towards the rest of the [management tools](Azure-MgmtGov-Tools) available for your newly-Azure cloud estate -- including [Azure Arc](Azure-MgmtGov-Tools-Arc), if you opted for a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud).
