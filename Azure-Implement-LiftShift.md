# Lift-and-Shift
A lift-and-shift conversion consists of taking an existing [VM](Azure-Implement-VMs)-based solution, and moving it into the cloud. This gives you the operational [benefits](CloudPhilosophy-Benefits) of the cloud, without any changes to your source code.

A conversion from an on-premises data center will particularly benefit from [scalability](CloudPhilosophy-Benefits-HighAvailabilityAndScalability#scalability), redundancy (which delivers both [high availability](CloudPhilosophy-Benefits-HighAvailabilityAndScalability#high-availability) and [reliability](CloudPhilosophy-Benefits-ReliabilityAndPredictability#reliability)), and [manageability](CloudPhilosophy-Benefits-Manageability#manageability).

Manageability is particularly important for VM-based solutions. So is [elasticity](CloudPhilosophy-Benefits-HighAvailabilityAndScalability#elasticity), which is how the cloud implements scalability. You can now expand your VMs' processing power, and the number of VMs running, in a manner no longer constrained by your available hardware.

## Use Cases
If you have an existing system and want to move it into a commercial cloud, lift-and-shift is the best approach.

It's particularly common for an organization to do a lift-and-shift when their contract for a data center has expired.

A lift-and-shift is also a good idea when an organization's hardware is getting old. If, in the coming year, someone is going to be buying new servers and storage to support your organization, why shouldn't it be a cloud provider rather than your organization?

This is especially true if hardware lifecycle management isn't part of your core business. A chain of banks, a hospital network, a regional health insurance provider, can leave the tasks of buying, maintaining, and upgrading computer hardware to the experts. You can rent it back with [consumption-based pricing](CloudPhilosophy-ConsumptionBasedPricing#consumption-based-pricing), reserve known quantities of [compute](Azure-Implement-Compute) with [reservations](CloudPhilosophy-ConsumptionBasedPricing#reservations) and [savings plans](CloudPhilosophy-ConsumptionBasedPricing#savings-plans), and do batch jobs with [spot VMs](CloudPhilosophy-ConsumptionBasedPricing#spot-vms).

## Non-Use Cases
If you're writing greenfield software -- if you're developing your software from scratch -- then you won't be able to do a lift-and-shift conversion, and it's unlikely that you'll want VMs as your software architecture. [Native compute options](Azure-Implement-Native), paired with [native storage options](Azure-StorageTypes), should be your default instead.

## The Conversion Itself
Microsoft provides a free service, [Azure Migrate](https://azure.microsoft.com/en-us/products/azure-migrate/), to create a streamlined conversion experience for any system currently using VMs. It's not entirely turn-key, but it's as close as they can get it, and it's been refined through many successful conversions. It can handle most situations straightforwardly, and will save you a lot of time and trouble even in the most unusual ones.

They also provide a variety of [data migration options](Azure-Storage-Migration), to further streamline the conversion.

And once in the cloud, the [Azure VMWare Solution](Azure-Implement-AVS) package makes it easy to operate and manage your VMs in familiar, straightforward ways.

## After the Conversion
A VM-based architecture is less efficient in the cloud than cloud-native designs would be, especially when running at the vast scale that the cloud enables. So lift-and-shift is the beginning of your system's journey, not its ultimate destination. But the Azure cloud also makes it easy to modernize a system incrementally, guided by business priorities and the ratio of expected cost to expected benefit, rather than requiring a single enormous rewrite.

Once your solution is functioning properly in the cloud, you can convert parts of it to [cloud-native compute](Azure-Implement-Native) and [cloud-native storage options](Azure-StorageTypes). These will let you get more work done with fewer resources, and so will mean spending less money.

If software development bandwidth exists, you can convert your system to a [stateless architecture](Azure-Implement-Architectures-Stateless) or refactor it into [microservices](Azure-Implement-Architectures-Microservices). Batch jobs can be implemented as [Functions](Azure-Implement-Native-Functions).

Static data can also be moved off of VM disks into cheaper [blob storage](Azure-StorageTypes-Blobs), and you can replace your existing database with [one of those maintained by the Azure cloud](Azure-StorageTypes-Databases), giving you the benefits of [PaaS](CloudPhilosophy-TypesAndEstates#paas).

Identity management and security are also easy to modernize after a lift-and-shift is complete. Microsoft provides powerful and robust [identity management tools](Azure-IAS-Identity), along with many other [Identity, Access, and Security](Azure-IAS) options. These can replace existing solutions, or be enabled and added with a minimum of overhead.

But by completing a lift-and-shift conversion, you're already in the cloud, enjoying many of its benefits. These modernizations and conversions can take as long as they need to.