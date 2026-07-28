# Data Migration
A vital part of migrating into the Azure cloud, is bringing your data with you.

If you're using [fileshares](Azure-StorageTypes-Files), the options for moving them into the cloud are discussed [in that article](Azure-StorageTypes-Files#moving-files).

For moving other data, your options are:

## Direct Transfer
Copy data from your network to the Azure cloud over a network connection. This is a straightforward, turnkey operation, supported by dedicated tools:

* [Azure Migrate](Azure-Implement-LiftShift-Migrate), the default solution for enterprise migrations. It handles VMs, appplications, databases, and files, all from a single landing point.
* Data Migration Assistant (DMA), used for SQL migrations; not on the AZ-900
* [AzCopy](Azure-StorageTypes-Files#AzCopy), discussed in more detail in the Files article
* [Storage Explorer](Azure-StorageTypes-Files#Storage Explorer), again discussed in Files

All of these tools provide encryption in transit, encryption at rest, and private endpoints for the data transfer. 

Knowing these tools' identities and use cases (apart from Data Migration Assistant) will be necessary for the AZ-900, but the details of Azure Migrate and the Data Migration Assistant are out of scope.

### Bandwidth Limitations
Direct Transfer tools can handle gigabytes or terabytes of data, but above that level -- or if you need to keep your data airgapped -- a Data Box is the better choice.

## Data Box
There was a joke back in the very early days of the Web, "never underestimate the bandwidth of a truck full of CD-ROMs driving across the countryside." Azure lets you do this for real, and you don't even have to burn the CD-ROMs first.

You can request an Azure Data Box -- a small one the size of an [IBC](https://en.wikipedia.org/wiki/Intermediate_bulk_container), or a large one the size of a shipping container and pulled by an 18-wheeler -- to be delivered to your data center. You plug it in, copy your data into it, and then send it back to the nearest Azure data center, where it's loaded into the Azure cloud.

The Data Box's data is encrypted, and the device itself is locked and tamper-resistant during transport.

This way of migrating into the cloud only makes sense if you have petabytes of data to move -- or if you need to move data from an air-gapped environment into an Azure private or government cloud. But sometimes this is the right choice; and the thought of doing data migration by cargo truck is certainly picturesque.

# File Shares and Migration
[Azure Files](Azure-StorageTypes-Files) -- which can be large directories, not just individual files -- can be swapped in for other SMB/NFS fileshares. You can keep files hosted on-prem after doing an Azure migration, or can move files into the Azure cloud before a [lift-and-shift](Azure-Implement-LiftShift) of your [compute](Azure-Implement-Compute).

Fileshares are only the right long-term solution in [a few narrow cases](Azure-StorageTypes-Files#use-cases); but in the process of data migration, they can take on a large role, and make everything work more smoothly.

Fileshares and migration are discussed in more detail in [the Files article](Azure-StorageTypes-Files#moving-files).