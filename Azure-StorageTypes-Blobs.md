# What is Blob Storage?
Azure Blob Storage holds large amounts of unstructured data in individual files -- often very large numbers of files. It acts as an object store, in which each blob is an individual object living at the same root level. This contrasts with filesystems, where each file has a position in its hierarchy; and with databases, where information is stored in structured records.

Originally designed for convenient Web hosting, it's turned out to have a lot of secondary applications. One of these is legal compliance. Azure blobs can be set up to be immutable after creation, and Blob Storage supports legal holds and retention times out of the box.

Conceptually, think of blob storage as similar to an FTP server or a tape drive, where [data lakes](Azure-StorageTypes-Blobs#Data-Lakes) are closer to a filesystem.

# Reliability
Azure's training materials discuss [Redundancy Tiers](Azure-Storage-RedundancyTiers), which provide [High Availability](CloudPhilosophy-Benefits-HighAvailabilityAndScalability#high-availability) and [Reliability](CloudPhilosophy-Benefits-ReliabilityAndPredictability#reliability), as a subset of blob storage. But these redundancy tiers are available for all Azure storage options; and as such, this wiki discusses them as [their own article](Azure-Storage-RedundancyTiers).

# Tiers
Blob storage comes in four tiers, Hot, Cool, Cold, and Archived. These have very different use cases.

## Hot Storage
Hot storage is like a cache. It's high-performance and expensive, good for holding things that will be accessed frequently.

### Use Cases
Delivering media content for a website.

Hosting frequently-accessed documents.

Hosting thumbnails and preview images.

Storing logs that are currently active, currently being written to.

## Cool Storage
Cool storage holds data that's accessed less frequently, where a bit of latency is acceptable in exchange for a lower price.

When you put data in cool storage, you're billed for 30 days of storage, even if it's moved or removed earlier; further billing occurs if it stays there. This is what the documentation means, when it says that data in cool storage is stored there for at least 30 days.

### Use Cases
Hosting customer invoices before they're moved to [Archived Storage](Azure-StorageTypes-Blobs#Archived-Storage).

Holding media for a streaming service. A particularly popular movie might be in Hot storage instead. When a movie is being streamed, CDN caching -- which Azure provides as a turnkey service, like a less elaborate version of [Front Door](Azure-Networking-Performance-FrontDoor) -- delivers it efficiently to the viewer.

Hosting copies of data for on-prem or cloud-hosted analytics.

Hosting slightly older logs, no longer being actively written but still in need of being read.

## Cold Storage
A tier introduced in 2023, hosting data that will need to be accessed much more often than in the Archived tier, but not as often even as Cool Storage. The chief advantage relative to Cool Storage is price.

When placing data in cold storage, you're billed for 90 days of storage immediately, and billed further if it remains there longer. This is what the documentation means, when it says that data's stored in cold storage for at least 90 days.

### Use Cases
Hosting a [data lake](Azure-StorageTypes-Blobs#Data-Lakes) for analytics.

Hosting human or animal genomes.

Hosting and analyzing huge quantities of telemetrics.

## Archived Storage
A data vault, cheap and long-lasting, Archived Storage holds data that's no longer going to be needed, probably; but that you absolutely don't want to get rid of, but that you need to be able to find and access.

Data in Archived Storage is held offline. Retrieval takes hours, sometimes as few as 1, sometimes 15 or more. There's also a "rehydration" fee for recovering it.

Data in Archived Storage is stored for at least 180 days; which is to say, when you archive data, you're billed for 180 days of storage immediately.

### Use Cases
Storing system backups. (Just make sure they can be restored!)

Supporting WORM ("Write Once, Read Many") compliance for system backups, and for anything that regulatory compliance requires you to keep indefinitely.

# Data Lakes
An Azure Data Lake is Blob Storage with support for a filesystem. [Data lakes](https://en.wikipedia.org/wiki/Data_lake) are a subject of their own, not very prominent in the AZ-900 exam. Suffice it to say that wherever a data lake is called for, Azure can provide one.

# Configuration
Hot, cool, and cold access tiers can be set up at the account level, although Azure doesn't support Archive-only accounts. All four account types, including Archive, can be set at the level of individual blobs, whatever the storage account's default settings are.

Hot-tier storage has a very high SLA, very low latency -- and a price to match. Cool and Cold tiers are progressively cheaper, higher-latency, and lower-SLA. Archive tier is the cheapest of all, and its latency is an hour or more. It has no SLA, since the data is offline; but archived data is extremely durable, and the Archive tier specializes in long-term retention.

## Storage Lifecycle Management
It's possible to set up lifecycle management rules to delete blobs in hot, cold, or cool storage, or even in archived storage. You can likewise create policies to transition them from one storage to another after some number of days, or when some other criterion is met.