# ActiveDirectory
Windows Server Active Directory, sometimes stylized ActiveDirectory or abbreviated to AD, is Microsoft's traditional identity-management tool. It can't manage cloud identities, but it needs to be used in Microsoft-based [hybrid estates](CloudPhilosophy-TypesAndEstates#hybrid-cloud), integrating with [EntraID](Azure-IAS-IdentityTools-EntraID) -- which was originally called "ActiveDirectory for Azure."

ActiveDirectory's technology stack is very different from Azure's, because it assumes a local network -- a LAN or intranet. This network will have connections to the wider Internet, but those connections will be firewalled, and logins will always come from within the intranet, never from the wider world.

But ActiveDirectory isn't neglected or obsolete; intranets need security just as much as Internet environments do. ActiveDirectory sports its own versions of [authentication methods](Azure-IAS-SecuringIDs-AuthMethods) and access control (achieving mostly the same goals as [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC), but [in different ways and starting from different assumptions](Azure-IAS-IdentityTools-AD#Authorization)); and its own kind of [SSO](Azure-IAS-SecuringIDs-AuthMethods#SSO). It also offers many other features which are outside the AZ-900's scope.

## Authentication
ActiveDirectory uses [Kerberos](https://en.wikipedia.org/wiki/Kerberos_(protocol)), a stateful, high-performance authentication system which requires a lot of trust within the network environment, but which avoids transmitting passwords in any form, even an encrypted one. There's also a fallback login method called [NTLM](https://en.wikipedia.org/wiki/NTLM), which Microsoft has deprecated, but is needed for certain legacy systems (the details of which are far outside the AZ-900's scope).

Instead of Kerberos and NTLM, [EntraID](Azure-IAS-IdentityTools-EntraID) uses [OAuth2](Azure-IAS-SecuringIDs-AuthMethods#OAuth) and [OpenID Connect](https://learn.microsoft.com/en-us/entra/identity-platform/v2-protocols-oidc) (which supports [SSO](Azure-IAS-SecuringIDs-AuthMethods#SSO): [stateless](Azure-Implement-Architectures-Stateless), token-based protocols which assume Web connections and [zero trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust).

## Authorization
Active Directory controls access to network assets that are physical or almost physical: computers, [NAS appliances](https://en.wikipedia.org/wiki/Network-attached_storage), [network appliances](https://en.wikipedia.org/wiki/Computer_appliance#Types_of_appliances), printers, applications, file shares, and the like.

Azure [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC) instead controls access to virtualized resources. Virtualized [compute](Azure-Implement-Compute) in Azure routinely comes from multiple servers, often from multiple data centers; storage comes from multiple NAS appliances (and maybe from data tapes stored offline, in case of [archived storage](Azure-StorageTypes-Blobs#archived-storage)); even network appliances are [virtualized](Azure-Networking-Filtering#network-virtual-appliances).

And so -- because it's operating in a more secure, more predictable environment -- ActiveDirectory's authorization model is simpler than EntraID's.

It contains four primary mechanisms:

### NTFS Permissions
These are filesystem-level permissions in Windows. If you've ever right-clicked on Properties and set something to read-only, you've interacted with them.

ActiveDirectory's role in NTFS permissions is modest: it adds group information that NTFS can interact with.

This has no counterpart in the Azure cloud.

### Group Membership
One or more individuals can be assigned to one or more groups. On its own, group membership does nothing, but it allows ACLs to be used.

### ACLs (Access Control Lists)
Per-object permissions that give a certain group permissions with this object.

Maybe only members of the Marketing group can print from the deluxe glossy-capable poster-sized printer on the 4th floor. Only members of Sales can access the Sales fileshare. Only developers can run IDEs, compile code, and run the "Prepare Deployment for Production" program.

The _very_ rough counterpart to ACLs and group membership in the Azure cloud is [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC), as implemented through the Azure cloud's [logical organization](Azure-LogicalOrganization).

Used in an on-premises LAN, RBAC would be both too permissive and too restrictive, and bloated with concerns that wouldn't apply within the borders of a trusted intranet. Used in the cloud, ActiveDirectory would be far too trusting.

### Delegation of Control
ActiveDirectory allows you to give someone limited administrator rights -- rights only over particular objects known to ActiveDirectory.

This doesn't translate into [EntraID](Azure-IAS-IdentityTools-EntraID) or the Azure cloud.

## Synchronization
When it coordinates with EntraID, ActiveDirectory stays current through [Entra Connect](Azure-IAS-IdentityTools-EntraID#entra-connect). Entra ID accepts synchronized ActiveDirectory identities as first-class Entra ID identities.

These Entra ID identities are not to be confused with [external identities](Azure-IAS-IdentityTools-EntraExternalIDs), which are identities derived from other clouds, or from other sources of identity.

(When you see "Continue with Google" or "Continue with Facebook," you're being prompted to create an external identity in the system in question. See [the article](Azure-IAS-IdentityTools-EntraExternalIDs) for details.)