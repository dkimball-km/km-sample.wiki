# Key Management
If you have [encryption keys](Azure-IAS-Encrypt#keys), you need to keep them safe.

Microsoft offers three approaches to encryption: Microsoft-managed keys, the default option; customer-managed keys, stored in the [Azure Key Vault](Azure-IAS-Encrypt-KeyManagement#Key-Vault); and customer-provided keys, which Microsoft discourages by default, but which do have their uses.

# Managed Key Types
## MMK
MMKs, Microsoft-Managed Keys, are keys generated and rotated by Azure itself. Not even your sysadmins ever see them. These keys are suitable for most workloads, and it's strongly recommended that you use them when you can.

## CMK
CMKs, Customer-Managed Keys, are keys that you create and replace, but that are stored in the [Azure Key Vault](Azure-IAS-Encrypt-KeyManagement#Key-Vault).

CMKs are required by many regulatory compliance frameworks. And the [Key Vault](Azure-IAS-Encrypt-KeyManagement#Key-Vault) can hold more secrets than CMKs. Most estates will use it, even if they don't use CMKs at all.

## CPK
CPKs, Customer-Provided Keys, are keys that you manage outside the Key Vault, and provide per-request.

Microsoft recommends against using CPKs when possible. But they're necessary for a few specialized storage operations; the details are outside the scope of the AZ-900.

A [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) estate which uses Azure for [bursting](https://azure.microsoft.com/en-us/resources/cloud-computing-dictionary/what-is-cloud-bursting/) [compute](Azure-Implement-Compute) will almost certainly use CPKs.

In a [multi-cloud](CloudPhilosophy-TypesAndEstates#multi-cloud) estate, Azure might not be the primary cloud. Keys might be stored in Amazon's AWS KMS, or in Google's GCP KMS, instead, and provided to Azure as CPKs.

So there's a time and a place for CPKs. But they shouldn't be the default choice.

# Key Vault
The Azure Key Vault securely holds encryption-related items: [passwords](Azure-IAS-SecuringIDs), [encryption keys](Azure-IAS-Encrypt#keys), and [TLS/SSL](https://en.wikipedia.org/wiki/Transport_Layer_Security) certificates. It's very important to keep these secrets from being hard-coded into your application's code, since code is hardly ever encrypted, and since these secrets will be replaced over time, to reduce the damage an attacker can do if they somehow acquire them.

Key management, of the sort provided by the Key Vault, makes it easier to control who can view and use a given key; to update and refresh keys over time; and to track usage of keys and secrets.

Key management is often required as a matter of regulatory compliance. Even when it isn't, it's wise to pay attention to it. Just about every cloud estate has some sort of sensitive information.

Azure Key Vault can send notifications to relevant teams before keys expire, and provides other useful tools. It also makes sure that audit logs (including its own) are as hard as possible to delete. It integrates out of the box with [Azure Storage](Azure-StorageTypes), [SQL](Azure-StorageTypes-Databases-SQL), [Kubernetes](Azure-Implement-Native-Containers#azure-kubernetes-services-aks), [App Services](Azure-Implement-Native#azure-web-apps-app-services), and [Functions](Azure-Implement-Native-Functions).

It's protected by [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC) on the [control plane](Azure-MgmtGov-ControlAndDataPlanes#Control-Plane), and by Key Vault Access Policies on the [data plane](Azure-MgmtGov-ControlAndDataPlanes#Control-Plane).

It's protected further by using [managed identities](Azure-IAS-IdentityTools-EntraID#Managed-Identities), so that there are no secrets in code; and by using keys backed by [Hardware Security Modules (HSMs)](https://en.wikipedia.org/wiki/Hardware_security_module), which are outside the scope of the AZ-900.