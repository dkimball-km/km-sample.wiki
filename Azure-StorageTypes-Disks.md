# Disk Storage
Azure Disk Storage provides virtual disks. Like VMs and containers, these aren't an emulator; rather, they're access to a controlled amount of information in physical disks in Azure data centers.

Azure disks come in fixed sizes, and arrive as unformatted blocks. You can format them in whatever way you want, and read and write from them however you like.

Disks use [Locally Redundant Storage (LRS)](Azure-Storage-RedundancyTiers#LRS) by default, making them durable within a single data center, but other redundancy tiers can be adopted.

These are "managed disks," meaning that the Azure cloud handles high availability, redundancy, and placement.

(Placement is not on the AZ-900 exam, but it means that Azure creates this virtual disk on physical hardware that meets its redundancy-tier and performance guarantees. It also tries to put the virtual disk in the same data center as the VM that will be using it, and to put the disk and the VM as physically close to each other as possible, to minimize latency. All of this is part of what you get for free when using Azure or another cloud, and would have to handle internally if running your own data center.)

# Tiers of Disk
Azure offers five tiers of disk storage. Listed from lowest cost per GB to highest performance:
* Standard HDD (S)
* Standard SSD (E)
* Premium SSD (P)
* Premium SSD v2 (P v2)
* Ultra Disk

Standard and Premium SSD support "bursting," giving higher performance for a short time when necessary.

Ultra Disk is used for workloads which need very high IOPS (input/output operations per second) and very low latency. It's particularly well suited to databases with large numbers of reads and writes.

# Use Cases
[Virtual machines](Azure-Implement-VMs) need dedicated hard disk space, and will format them and install software on them. A given VM can use multiple disks; think of how a desktop might have a small SSD for the operating system and certain key programs, and a large HDD for everything else.

Disk snapshots allow a complete, 1:1 backup of a given disk's contents at a given point in time. These are a major real-world use case.

Azure's turnkey [databases](Azure-StorageTypes-Databases) are built on Disk Storage.

# Shared Disks
A VM can use multiple disks. Can multiple VMs use the same disk?

Yes. But this subject isn't on the AZ-900, and a cloud expert will only admit that it's possible through gritted teeth.

This arrangement is called a Shared Disk. It's limited to the highest-performance disk types: Premium SSD, Premium SSD v2, and Ultra Disk.

Shared Disks are used to support Windows Server Failover Clustering, SQL Server Failover Cluster Instances, and SAP SCS and ASCS clusters. If you're not sure what those are or what they're used for, that means that you don't need Shared Disks.

Instead, to share data within your cloud estate, use [Files](Azure-StorageTypes-Files), [databases](Azure-StorageTypes-Databases), or the [Service Bus](Azure-Integration-ServiceBus).
