# Control Plane and Data Plane
Azure's [Management and Governance tools](Azure-MgmtGov) treat the system as consisting of two levels, the Control Plane and the Data Plane. The control plane is about managing Azure resources; the data plane is about using them.

The contents of individual services' data planes are out of scope for the AZ-900, but the control-plane/data-plane distinction is absolutely present.

## Control Plane
The control plane is the parts of a turnkey service that are governed by the [Azure Resource Manager (ARM)](Azure-MgmtGov-ResourceManager) and [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC).

It controls who can manage a service, including creating and removing it, and granting [identities](Azure-IAS-Identity#what-is-and-isnt-an-identity) permission to use it.

## Data Plane
The data plane is all the data that your cloud estate stores. Your business data is the most important part, but everything else is part of the data plane too; old messages in your [Service Bus](Azure-Integration-ServiceBus) are just as much part of the data plane as your accounting invoices or tax returns.

In most cloud estates, the data plane will mostly exist in Azure's turnkey [storage services](Azure-StorageTypes), but it can exist in services or [microservices](Azure-Implement-Architectures-Microservices) that you've written as well. It can even exist in some [compute services](Azure-Implement), especially [VMs](Azure-Implement-VMs), which normally have their own hard disks.

If an identity received the right permissions in the control plane, it can make changes in the data plane. It can add data to a service; and depending on how the service is configured, it might also be able to edit or remove data.

Depending on the service, identities might be able to make changes to the data plane without needing RBAC permissions. This is outside the scope of the AZ-900.

Creating a storage account is a control-plane task. Uploading a blob into it is a data-plane one.