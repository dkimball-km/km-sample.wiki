# Azure VMWare Solution
Azure VMWare Solution (AVS) is a [lift-and-shift tool](Azure-Implement-LiftShift), taking your on-prem VMWare operations and moving them into an [IaaS](CloudPhilosophy-TypesAndEstates#iaas) configuration in the Azure cloud all at once.

The level of effort for an AVS conversion is about the same as migrating from one data center to another. Microsoft estimates that about 20% of the work has to be done manually, while the rest can be handled by configurations of their existing tools.

Once in the cloud, you can modernize over time, at your own pace. But there's no need to change even a line of code when doing an AVS conversion.

## Use Cases
Unlike native Azure VMs and other forms of native Azure compute, AVS can handle legacy workloads -- which are another name for legacy code. In this case, a legacy workload is anything that can't be adapted to run on what Azure provides by default, without an uneconomical level of software archaeology and re-writing.

Common categories include monolithic software that can't be containerized; software that needs a depreciated framework (COM+, MSMQ, older forms of Java Enterprise Edition); software dependent on old versions of Windows or Linux; software with assumptions about your network, whether IP addresses, hostnames, or anything else; and software where the source code has been lost, or is not properly understood by anyone currently at the company.

And from Azure's perspective, any software that specifically requires VMWare is also a legacy workload, even if it's well-understood and under active development. Such software will also need to be deployed in AVS.

## When Not to Use
### Greenfield Development
If you're writing greenfield software, you probably don't want to use Azure VMs in general, and you have particularly little reason to use AVS. Choose a suitable form of [native compute](Azure-Implement-Native) instead.

### Cost and Performance Issues
AVS is cheaper, more performant, and more scaleable than running your own data center (especially if you're close to needing a hardware refresh), but it's the most expensive, least performant, and least scaleable of Azure's various compute options. After moving to AVS, you're well advised to try to move to Azure VMs or native compute over time.

### VM Flexibility
Unless you need exactly the same VM configuration, you're better off with Azure VMs than with AVS.

### Deep Azure Integration
Azure-native features that are highly relevant to VMs -- like [Autoscale](Azure-MgmtGov-Tools-Monitor#azure-autoscale), [Load Balancing](Azure-Networking-Performance-LoadBalancer), [Azure Monitor](Azure-MgmtGov-Tools-Monitor), [Identity Management](Azure-IAS-Identity), and [Azure Policy](Azure-MgmtGov-Policy) -- can work with AVS, but not especially efficiently, and only with a good bit of configuration.

## Advantages
The biggest advantage here is [scalability](CloudPhilosophy-Benefits-HighAvailabilityAndScalability#scalability); you're no longer constrained by your data center's processing power.

You also benefit from [consumption-based pricing](CloudPhilosophy-ConsumptionBasedPricing) -- you're no longer paying for your data center when it sits idle -- and the [IaaS form](CloudPhilosophy-SharedResponsibility#iaas) of the [Shared Responsibility Model](CloudPhilosophy-SharedResponsibility). Microsoft now handles provisioning and replacing hardware, keeping physical network connectivity in place, and all the other low-level tasks of running a data center.

You also get the rest of the suite of Azure products, which can replace your non-differentiating functionality. You no longer have to write your own hypervisor, maintain your own storage-area network (SAN), or think about power and cooling infrastructure. You also get Microsoft tech support when needed.

And there's another benefit as well: your VMWare admins don't need to re-train and adopt new tools. They can continue to use vCenter, vSphere, NSX-T, and even HCX, in the same way they did before your move to Azure.

## Tools and Toolchains
The same tools that you used before the migration will continue to work. VMWare's HCX Cloud Manager tool is integrated into Azure. (And it has a role to play in AVS migrations as well!)

You can also switch to [Azure Arc](Azure-MgmtGov-Tools-Arc), which offers very easy management of your own data center or private cloud, as well as your Azure cloud deployment.

## Landing Zones
Azure provides "Landing Zones," templates for considering how to carry out a platform migration or perform another task.

Much of this work is automated, in the Azure Landing Zone Accelerator. Microsoft estimates that about 20% of the work in an AVS conversion will need to be done by hand, and the rest can be done with their tools.

When using the Landing Zones tool, you fill out a Q&A explaining your policies and the like, and then Azure shows and reports how it will implement them, to the extent that it can.

Microsoft also furnishes reference implementations to examine, and tools that can move you directly into any of these reference implementations, if any are fully suitable for your purposes.

They also provide a reference network topology: a private cloud as a service, deployed in Azure. There's even a Microsoft tool to create this private cloud.

## Preserving Performance
The main potential issue here is network bandwidth, since AVS nodes are physically separate from Azure-native compute. To maximize performance, deploy your AVS and any Azure resources you want to use with them into the same [Availability Zone](Azure-PhysicalImplementation), and certainly the same Region.

[Azure ExpressRoute](Azure-Networking-Connectivity-ExpressRoute) can connect your data center or private cloud to AVS at very high speeds.

## Differences from Azure VMs
[Azure VMs](Azure-Implement-VMs) use Azure's native VM implementation, including its Hyper-V hypervisor. These VMs are managed through the [Azure Portal](Azure-MgmtGov-Tools-Portal), the [Azure Resource Manager](Azure-MgmtGov-Tools-ResourceManager) (ARM), and other tooling compatible with them. Converting from VMWare to Azure VMs generally requires some code changes, and certainly changes to software configuration.

Azure VMWare Solution instead runs VMWare's software stack (the vSphere hypervisor, vCenter for management, vSAN, NSX-T for load balancing, and HCX for hybrid-cloud connectivity) on Azure-managed IaaS hardware. No changes to code or software configuration are involved.
