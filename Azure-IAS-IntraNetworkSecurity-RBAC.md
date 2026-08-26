# Role-Based Access Control (RBAC)
Azure RBAC gives an identity one or more roles, and gives a role one or more permissions. What an identity can do, with a given resource, is limited by its permissions.

Neither a phlebotomist nor a pharmacist can access the billing system. Someone doing software QA can't access production at all. Certain identities can [elevate their privileges](Azure-IAS-PrivilegedIdentityManagement) to the point where they can change anything, but they don't do so except when they need to do one particular task.

All this follows the principle of [least-privilege access](Azure-IAS-IntraNetworkSecurity-ZeroTrust#use-least-privilege-access).

This is not innovative or unique to Azure. [ActiveDirectory](Azure-IAS-IdentityTools-AD) does the same, and it's been standard practice in software administration for decades. But much of Azure security is built on it.

## RBAC Permissions
RBAC permissions are what allow identities to do things in your cloud estate. These permissions are Read, Write, Create, Delete, and Change RBAC Permissions. They're given to a role, which is given to one or more identities.

### Scoped and Cumulative Permissions
RBAC applies to any of the scopes in the [logical organization of Azure](Azure-LogicalOrganization), from [Management Group](Azure-LogicalOrganization#Management-Group) down to individual [Resource](Azure-LogicalOrganization#Resource).

Permissions flow downwards. If a role has a certain permission at a certain scope, it has at least that level of permission for everything within that scope, even if it hasn't been explicitly given that scope. A Billing Administrator who's been given Read access to the entire Billing management group has Read access for each department-level billing subscription, even if they don't have any explicit permissions for any of those subscriptions.

Permissions are cumulative. If an identity has Read access from one of its roles and Write access to another, it has Read-Write access.

## RBAC and Entra ID
Azure has one set of identities, in [Entra ID](Azure-IAS-IdentityTools-EntraID). It has one set of groups, called [Security Groups](Azure-IAS-IdentityTools-EntraID#security-groups), which are created in Entra ID.

But a Security Group, or an individual identity, can be assigned roles, and thus given permissions, in two subsystems: EntraID and RBAC.

EntraID permissions are assigned to an EntraID role by an EntraID administrator. They can give an identity the right to create other identities, and to create Security Groups. They can give login access to some tools, but this is discussed further below.

RBAC permissions are assigned to an RBAC role by an RBAC administrator (an RBAC Owner or User Access Administrator). These permissions let their holder view data in your cloud estate, make changes to it, and add or remove services from it.

You can give roles to either an identity or a Security Group, but beyond the smallest cloud estates, roles are normally given to Security Groups to minimize overhead. Remember that an identity can belong to any number of Security Groups.

### Login Access
Azure services can use OS-level credentials, RBAC, or Entra ID to allow identities to use them.

Generally speaking:
* [Entra ID](Azure-IAS-IdentityTools-EntraID) does sign-ins for complete or near-complete applications: for [SaaS](CloudPhilosophy-TypesAndEstates#saas)-like services
* RBAC handles automatic-access credentialing for medium-level, [PaaS](CloudPhilosophy-TypesAndEstates#paas) services
* OS-level credentials are used for low-level [IaaS](CloudPhilosophy-TypesAndEstates#iaas) services

But the only way to know for sure which login method a service uses is to look it up. 

The login methods that particular services use, are outside the scope of the AZ-900.

### EntraID and RBAC Administrators
In normal times, [Entra ID](Azure-IAS-IdentityTools-EntraID) and RBAC administrators have non-overlapping roles, working in different systems. ([Resource Manager](Azure-MgmtGov-ResourceManager) is where RBAC administrators make changes.) A sufficiently large cloud estate will have both full-time EntraID administrators and full-time RBAC administrators, whose duties don't overlap.

Azure reserves a back door in case all RBAC administrators somehow lock themselves out. An EntraID Global Administrator can "elevate access" temporarily, giving himself the RBAC User Access Administrator role. With this, he should assign someone else the RBAC Owner or User Access Administrator role, and then set his elevated access aside. (Elevated access is discussed in more detail in the article on [Privileged Identity Management](Azure-IAS-PrivilegedIdentityManagement).)

## Specific Roles
The most important RBAC roles are Owner, Contributor, and Reader. There are hundreds of roles outside the scope of the AZ-900, like User Access Administrator, Storage Blob Data Reader, and Key Vault Secrets Officer, which give permission to use particular [PaaS](CloudPhilosophy-TypesAndEstates#paas) services in certain ways.

Owner includes full administrative permissions.

Contributor can read and write, create and delete, but can't change a resource's RBAC permissions for other identities.

Reader can read but not write, can't create or delete, and can't change RBAC permissions.

## Implementation
RBAC is tracked and enforced by [Resource Manager](Azure-MgmtGov-ResourceManager).