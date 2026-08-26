# Locks
ARM can add or remove one of two locks for a [resource](Azure-LogicalOrganization#Resource).

Both locks only take effect at the [control plane](Azure-MgmtGov-ControlAndDataPlanes#control-plane) level. A resource with ReadOnly can still be edited at the [data plane](Azure-MgmtGov-ControlAndDataPlanes#data-plane).

## Effects of Locks
When you apply a lock, it affects the operation of parent entities in the same [resource group](Azure-LogicalOrganization#Resource-Group) and further up the hierarchy. What this means in practice is that if any Resource in a Resource Group has a Delete or Read-only lock, you can't delete the Resource Group.

You can still cancel a [Subscription](Azure-Azure-LogicalOrganization#Subscription) if resources under it are locked, but if you do, the resources under it will be deactivated rather than deleted immediately. They'll only be deleted after a waiting period.

## Types of Locks
### Delete
The Delete lock, called CanNotDelete on the command line, means that this resource can't be deleted.

Delete locks are widely used in most cloud estates, since there are many things you don't want to accidentally erase. [Firewalls](Azure-Networking-Filtering#azure-firewall) and other [virtual appliances](Azure-Networking-Filtering#network-virtual-appliances), [VNets](Azure-Networking-VNets), [storage resources](Azure-StorageTypes), [Key Vaults](Azure-IAS-Encrypt-KeyManagement#key-vault), and [managed identities](Azure-IAS-IdentityTools-EntraID#managed-identities) are among the resources that Delete locks normally protect.

You shouldn't apply Delete locks to scalable compute resources (like [VMSS](Azure-Implement-VMs-Deployment#vm-scale-sets), [container apps](Azure-Implement-Native-Containers#azure-container-apps-aca), and [Kubernetes pods](Azure-Implement-Native-Containers#kubernetes-pods)); a Delete lock would keep them from scaling down.

Delete locks also shouldn't be applied to [IaC resources](CloudPhilosophy-Benefits-Manageability#deploying-compute-instances), which are frequently deleted and redeployed by [ARM templates](Azure-MgmtGov-ResourceManager#templates-bicep-json).

### Read-only
The Read-only lock, called ReadOnly on the command line, is not the same thing as Read-Only on a file or a hard disk. Be aware of this; this is a _very_ common pitfall on the AZ-900.

When a resource is locked as Read-only, you can't restart it or reconfigure it, you can't delete it, and you can't modify child resources (like [subnets](Azure-Networking-Subnets) of a [VNet](Azure-Networking-VNets#vnets-virtual-networks)).

You also can't use autoscaling triggered by [Azure Autoscale](Azure-MgmtGov-Tools-Monitor#azure-autoscale) -- which is also a [control plane](Azure-MgmtGov-ControlAndDataPlanes#control-plane) operation. This is another common pitfall on the AZ-900: "ReadOnly still lets resources run" isn't quite true of them.

But you can still read and write data in a Read-only resource, since that's an operation on the [data plane](Azure-MgmtGov-ControlAndDataPlanes#data-plane). You can still write to disk; you can still create new logs, and receive and process network traffic.

## Locks and Scalable Compute
It's a bad idea to apply either type of lock to scalable compute resources, like [VMSS](Azure-Implement-VMs-Deployment#vm-scale-sets), [container apps](Azure-Implement-Native-Containers#azure-container-apps-aca), and [Kubernetes pods](Azure-Implement-Native-Containers#kubernetes-pods). Delete keeps such resources from scaling back down; Read-only keeps them both from scaling up and from scaling down.