# Azure Storage Services
If you want to get anything done, you need a place to put your data.

In fact, you need a number of places, each with different characteristics. There's always a tradeoff among speed, permanence, and cost. The right sort of storage for temporary messages currently being delivered from one service to another, for static images to be served as part of your website, for your internal users' passwords, and for your database, will have very different characteristics.

Azure provides the following types of storage:
* [Blobs](Azure-StorageTypes-Blobs), which provide enormous storage capacity cheaply; they're best for large data files with little structure
* [Disks](Azure-StorageTypes-Disks), usable by [Azure VMs](Azure-Implement-VMs) and [databases](Azure-StorageTypes-Databases), offering better performance than Blobs but charging higher prices
* [Files](Azure-StorageTypes-Files), read and written by [native compute services](Azure-Implement-Native), and potentially by [Azure VMs](Azure-Implement-VMs) with the right network settings
    * Files are good for [lift-and-shift conversions](Azure-Implement-LiftShift), a cheap-and-cheerful sort of [integration](Azure-Integration), and compatibility with [SMB](https://en.wikipedia.org/wiki/Server_Message_Block) and [NFS](https://en.wikipedia.org/wiki/Network_File_System) for networking. But they are to [databases](Azure-StorageTypes-Databases) what [VMs](Azure-Implement-VMs) are to [native compute](Azure-Implement-Native). When a database can be used instead, it should be.
* [Storage Queues](Azure-StorageTypes-Queues), which primarily provide a messaging store for [integration](Azure-Integration).
    * Storage Queues are not to be confused with [Service Bus queues](Azure-Integration-ServiceBus#Queues), a subdomain of [Integration](Azure-Integration)
* [Databases](Azure-StorageTypes-Databases), a familiar gold standard of structured storage; Azure provides a variety of database types

## Azure Storage Accounts
Storage is managed through a Storage Account, which can contain any or all of these storage types. A cloud estate is likely to have multiple storage accounts, but they'll be separated by department, not by function. "Billing," "Medical Device Design," and "Industrial Robotics" are plausible storage accounts; "Queues" and "Bulk Storage" are a sign that something in your estate design has gone wrong.

## [Redundancy Tiers](Azure-Storage-RedundancyTiers)
Azure provides a wide variety of redundancy tiers, offering different balances of cost, reliability, and performance. These are important both for the AZ-900 exam and for actual design and operation of Azure systems, and are discussed in [their own article](Azure-Storage-RedundancyTiers).
