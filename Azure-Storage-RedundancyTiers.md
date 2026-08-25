# Archival Redundancy Tiers
All Azure storage solutions have a choice of redundancy tiers. Microsoft's training materials engage with redundancy tiers as a subset of [Blobs](Azure-StorageTypes-Blobs), because the choice of redundancy tier might be wildly different between one Blob Storage and the next; but they're relevant and available for all storage services.

Even the lowest Archival Redundancy Tiers provide an enormous number of [nines](CloudPhilosophy-Benefits-HighAvailabilityAndScalability#what-are-nines). This is very much by design; an application targeting four or five nines of universal uptime might have difficulties elsewhere, but data storage, at least, will not hold it back.

# Specific Tiers
These arranged from least complex to most -- and from cheapest to most expensive. As redundancy increases, cost increases as well.

## LRS, Locally Redundant Storage
11 [nines](CloudPhilosophy-Benefits-HighAvailabilityAndScalability#what-are-nines)

3 copies of your data, in one data center. Protects against drive/rack failure, but not against datacenter loss. The cheapest, simplest tier; available in every Azure plan, from the most basic to the most premium (and high-performance).

Data is only replicated within a [Region](Azure-PhysicalImplementation#Regions) LRS and ZRS, but it's replicated synchronously: when Azure sends data to the main hard disk, it sends the same data to the backup hard disks at the same time. This grants strong consistency.

## ZRS, Zone-Redundant Storage
12 nines

3 copies of your data, 1 per [Availability Zone](Azure-PhysicalImplementation#Availability Zones); available only in Regions with multiple Availability Zones. Protects against datacenter loss but not region loss.

Data replication within a region -- both in LRS and ZRS -- is synchronous, providing strong consistency.

Data remains available for IO operations when one zone goes down, but it might not if two go down -- if both replicas are lost, and now there's only one copy of the data.

[DNS](Azure-Networking-DNS) [repointing](Azure-Networking-DNS#alias-record-sets) occurs during recovery.

## GRS, Geo-Redundant Storage
16 nines

Two copies of LRS: one in your primary Region, one in a secondary Region. Protects against region loss. Secondary LRS is not readable unless Azure fails over to it.

The secondary Region is automatically chosen by Azure, based on existing Region Pairs.

If failover occurs and the primary Region can't be recovered, there's a risk of data loss. Data is updated asynchronously from the primary Region to the secondary. This produces a Recovery Point Objective (RPO), a point up to which the secondary Region is current. This RPO trails behind the primary Region's state of affairs, sometimes by as far as 15 minutes, occasionally by more. So if a Region is permanently lost, data between the RPO and the present will be lost as well.

Data replication across Regions is based on eventual consistency, asynchronous replication. As of 2026, there's no SLA on how long it takes to replicate data to the secondary region. (However, data replication within a region is synchronous. Strong consistency within a region; eventual consistency across regions.)

## RA-GRS, Read-Access Geo-Redundant Storage
16 nines

Like GRS, but the secondary Region is also readable.

## GZRS, Geo-Zone Redundant Storage
16 nines

Takes geography into account in ways that standard ZRS doesn't, at least not completely.

Provides a ZRS in your primary region and an LRS in your secondary region.

Region loss risks loss of data; the disclaimers from the GRS section still apply.

But this protects against both zone and region loss.

## RA-GZRS, Read-Access Geo-Zone-Redundant Storage
The most robust and expensive of them all. 16 nines, and would have more if the Planck unit of time was smaller.

Provides ZRS in your primary region, LRS in secondary region, and the secondary region is readable.

### Motivation
The principle behind RA-GZRS is this: if there's something that you must always, under all circumstances, be able to read -- if being unable to read it would get people killed (whether by not knowing what their medical allergies are, or by losing track of an 80MPH freight train somewhere in your signals network, or in any other manner), or would brick people's credit cards, or would cause immense financial loss to your organization -- then RA-GZRS is necessary.

### Use Cases
Given that the secondary region trails a little behind the primary one, RA-GZRS' use case isn't immediately obvious. But it's necessary for organizations that _must_ remain able to read their data at all times, even during a full regional outage, even if the data is a little stale. (Meaning not requiring monotonic reads, as noted above.)

The textbook example would be a global e-commerce retailer, with business in the Americas, Europe, the Middle East, and Asia. If they lose their primary region, they still need to be able to serve images, metadata, and the like, in real time, even if they can't do sales until the region is back up or a failover has occurred. Even if writes are paused, reads must continue.

Likewise, banks and hospitals must have reads at all times. Hospitals can afford to pause writes during a disaster; they will get people killed if they pause reads.

SaaS platforms also need read access at all times; ideally write access as well. For them too, RA-GZRS is worth paying for.

Certain industrial processes -- including logistics tracking, global inventory systems, and manufacturing telemetry -- likewise need always-on read access to their databases, even if the data is a little stale, and even if writes are paused.

Media companies want to store their metadata, thumbnails, subtitles, and the like, and have them always available. If a region goes down, they can stream from CDN caches, but they need the metadata at all times. And metadata being 15 minutes out of date is unlikely to be a problem.

It's likely that some parts of a large enterprise system will be GZRS, others RA-GZRS.

### When is GZRS better than RA-GZRS?
Is GZRS sometimes the better choice than RA-GZRS?

Yes. Both redundancy tiers will have a role in large cloud estates. Specific use cases are as follows:

#### Cost-sensitive workloads
Cost-sensitive workloads. Startups are unlikely to want to pay for RA-GZRS, and are unlikely to face regulatory requirements or safety risks that require it. Internal systems, analytics pipelines, and non-critical SaaS features can also make do with GZRS.

These are the obvious use case for GZRS over RA-GZRS -- but there are others as well.

#### Avoiding Stale Reads
Use GZRS instead of RA-GZRS in situations where stale reads would be harmful if not dangerous. That means credit cards, along with real-time bidding systems, and inventory systems with strict consistency; and systems that require monotonic reads.

A monotonic read means that once you have seen a newer version of a piece of data, you will never again see an older version of that data, no matter where you read from. This is a weaker guarantee than strong consistency, but a stronger one than eventual consistency.

Systems that require monotonic reads include financial ledgers, inventory systems, user profile and settings systems, workflow [state machines](https://en.wikipedia.org/wiki/Finite-state_machine), distributed session management, and real-time auction systems -- which aren't just eBay and the like, but are also used under the hood to serve advertising online.

#### Meta-tasks
GZRS is better than RA-GZRS for meta-tasks, for things inside your organization that a customer is unlikely to know about:

* Write-heavy tasks where reads can be put off for a bit. [Telemetry](Azure-Integration-EventHub), [IoT](Azure-IoT) sensor streams, log pipelines, batch processing tasks -- these are better off with GZRS than RA-GZRS.
* Systems that can be paused during an outage: internal reporting systems, nightly batch jobs, back office tools, and the like.
* Data that is seldom read but must always be available and readable: compliance archives, audit logs, research data, long-term backups.
* Applications that already do their own internal failover, where RA-GZRS would be overkill.

# Account Type and Availability
Not all of these archive modes are available for all products. Your access is determined by your account type:

## Standard General-Purpose v2:
The standard account type, supporting most scenarios.

This said, its [file shares](Azure-StorageTypes-Files) are limited to SMB (Server Message Block; for Windows) only, not NFS (Network File System; for Linux). If you need NFS, use the Premium File Share type.

Supports [blob storage](Azure-StorageTypes-Blobs) (including data lakes), [queue storage](Azure-StorageTypes-Queues), [table storage (including all forms of database)](Azure-StorageTypes-Databases), and [Azure Files](Azure-StorageTypes-Files).

Allows all redundancy options: LRS, GRS, RA-GRS, ZRS, GZRS, RA-GZRS
	
## Premium Block Blobs:
A premium (high-performance) account for certain types of [blob storage](Azure-StorageTypes-Blobs): Block Blobs and Append Blobs. Recommended when you need blob storage of these sorts, plus at least one of high transaction rates, small-for-blobs objects, or consistently low storage latency. Doesn't support Data Lake Gen2 features, which are otherwise available in Azure Blob Storage.

Supports Blob Storage, including data lakes.

Allows LRS and ZRS redundancy.

## Premium File Shares:
Premium/high-performance; [file shares](Azure-StorageTypes-Files) only. Recommended for high scale; for high performance requirements; and if you need support for both SMB (Windows) and NFS (Linux) file shares.

Supports Azure Files only.

Allows LRS and ZRS redundancy.

## Premium Page Blobs:
Not on the AZ-900.

A premium storage account type, that supports "page blobs" and nothing else.

Page Blobs are not used for serving websites; they're used for [Azure Managed Disks](Azure-StorageTypes-Disks) (OS or data disks), database workloads, and random-access I/O. [Azure VMs](Azure-Implement-VMs) use them under the hood, to provide storage for their disks.

Allows LRS redundancy only.