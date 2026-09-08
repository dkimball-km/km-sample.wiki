# Azure File Storage (sometimes Azure Files)
Azure File Storage provides fileshares in the cloud. This article will use "file," "File," and "fileshare" interchangeably.

A "File" or "fileshare" can be a directory and can have subdirectories; it's not limited to an individual file. Think of a fileshare as a detached subtree of a filesystem, which can be re-attached anywhere.

Unlike Blobs, Files don't support immutability. The assumption is that the file will be fairly small and straightforward, used for the same things you'd use a fileshare for in an on-prem network.

# Tooling
Azure Files support both of the standard fileshare protocols, SMB and NFS. SMB is Windows-specific, and NFS is Linux-specific; supporting both at once gives them a niche in system interoperability.

An Azure fileshare can be swapped in to a local network overnight, as part of a cloud migration.

Azure provides a number of tools to manage files:
* [Azure CLI](Azure-MgmtGov-Tools-AdminTools#Azure-CLI)
* [Azure PowerShell](Azure-MgmtGov-Tools-AdminTools#Azure-PowerShell)
* The [Azure Portal](Azure-MgmtGov-Tools-Portal)
* [Storage Explorer](Azure-StorageTypes-Files#Storage-Explorer)

# Use Cases
Azure Files can directly replace Windows file serves, departmental shared drives, and NASes (Network-Attached Storage devices). This is probably their most important use case.

Azure Files also have a major role in cloud migrations, since you can replace fileshares from an existing on-prem network with Azure fileshares 1:1.

Azure Files are used behind the scenes in [Azure Virtual Desktop](Azure-Implement-VirtualDesktop), allowing users to have roaming profiles and home directories.

They can share files across platforms. SMB is Windows, NFS is Linux, and Azure's fileshares support both protocols at once.

And they're used in all the ways that a standard fileshare is used. For example:
* Shared configuration files. Mounted to your network as an Azure File, a single XML or JSON config file, or a single Windows .INI, can be used by any number of VMs, containers, or both at once.
* Shared state for legacy apps. Some older applications use files to track locks, session sate, and job coordination; some have shared temporary working files. Azure Files is the cloud-friendly way to support these applications.
* Shared storage for containers. Azure files can be mounted directly into container apps and AKS pods.
* Storing application binaries, furnishing DLLs, plugins, and modules to whichever compute resources need to read them.

# When Not to Use
Azure offers many ways to structure data, presenting and caching it in various ways, enforcing [tagging](Azure-MgmtGov-Organization-Tagging) and [compliance](Azure-MgmtGov-Policy#compliance-view), enforcing schemas and lifecycles, automatically categorizing and archiving data. It also offers fileshares.

Files have a place in an Azure system, but if you use them as your primary storage mechanism, you're leaving a lot of possibilities on the table. Files can make a good intermediate target in a [lift-and-shift](Azure-Implement-LiftShift) migration, but the ultimate target for most data should be [Blob Storage](Azure-StorageTypes-Blobs) or [databases](Azure-StorageTypes-Databases).

# Other Features
## Snapshots
Like [Disks](Azure-StorageTypes-Disks), Azure Files support snapshots, allowing backups of the entire fileshare at a given point in time.

## Performance Tiers
Azure Files offer two performance tiers:
* Standard (HDD)
* Premium (SDD)

When you need very high performance, use [Disks](Azure-StorageTypes-Disks) instead, which offer a much deeper bench of low-latency, high-performance, increasingly expensive tiers.

## Authentication
Azure Files use Azure's standard authentication tools, [EntraID](Azure-IAS-IdentityTools-EntraID) (which in turn supports Kerberos) and [ActiveDirectory](Azure-IAS-IdentityTools-AD). This lets Files integrate seamlessly with the rest of your cloud estate.

## Permissions
Azure Files support Microsoft-standard NTFS ACLs (Access Control Lists). As with authentication, there's nothing groundbreaking here. Azure Files are meant to integrate seamlessly, and to support known-good tools.

# Moving Files
These tools will let you move and interact with individual files, or small groups of them. They're meant for ongoing operations, rather than for a migration into or out of the Azure cloud.

## AzCopy
AzCopy is a command-line command: unidirectionally copy blobs or files, from or to a storage account. Upload, download, copy (whether by command-line instruction or through a batchfile), and synchronize. This is a cloud version of Windows "copy" and Unix "cp", which doesn't sound revolutionary on its face; but having such a tool in the cloud is a big deal.

AzCopy is optimized for speed, and can be very fast, while still checking permissions and caring about authentication. It can move data in and out of Azure Storage, and so in and out of the entire Azure cloud, very quickly. At least if you have the bandwidth.

## Storage Explorer
Azure Storage Explorer is the Azure version of Windows' File Explorer, and gives comparable functionality: a GUI to see and manage files and blobs in an Azure storage account. It can also manage queues and tables. It's typically used for ad-hoc operations by developers and admins; it's meant for small-scale, one-time, human-driven tasks, not for automation.

Storage Explorer runs on Windows, Mac OS, and Linux, and uses AZCopy on the backend for its management tasks.

## File Sync
Azure File Sync is a more cloud-specific tool. It lets you move your existing fileshares into Azure Files, and continue to interact with them as fileshares, while creating new ones that similarly work seamlessly as fileshares. (When using Azure File Sync, the copy in the cloud is the sole source of truth; the copies on on-prem servers are caches.)

Once Azure File Sync is installed on a local Windows server, all connected fileshares on your server will remain bidirectionally synced with the originals in the Azure cloud.

With Azure File Sync set up, you can access and interact with the relevant files using the SMB protocol on your Windows server. You can also use FTPS if your Windows server supports/exposes it. And likewise NFS, again if the Windows server already supports and exposes it. In this case you're interacting with the underlying NTFS files, but not directly interacting with the NFS layer.

You can have as many cached local copies as you like, anywhere in the world. You can replace a failed local server by installing Azure File Sync on a new server in the same data center. And you can set up cloud tiering for these files, caching the most frequently accessed ones locally, while the less-often-accessed are not cached -- but their file syncs still allow the server to pull these files down from the Azure cloud, and write changes back up to it, as necessary.