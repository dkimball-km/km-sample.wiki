# EntraID
EntraID is Microsoft's cloud-based identity and access service. It can be used both to sign in to your cloud estate, and to sign into Microsoft-provided [SaaS](CloudPhilosophy-TypesAndEstates#saas) cloud applications, like Microsoft 365 (formerly Office365).

EntraID is so strongly [PaaS](CloudPhilosophy-TypesAndEstates#paas) that it's almost [SaaS](CloudPhilosophy-TypesAndEstates#saas) itself. You control the accounts, while Microsoft provides the software and keeps it running.

Microsoft's online services -- Microsoft 365, Azure itself, Microsoft Dynamics CRM Online -- already use EntraID.

## Tenants
An EntraID tenant is a given instance of EntraID. It's generally coterminous with the Azure part of your cloud estate, but it might be smaller.

Regulatory compliance or the need for data isolation might cause you to set up multiple tenants. Or you might have acquired another company or been acquired by one, and decided that keeping multiple tenants was the better choice: maybe just for now, while you work on integration; or maybe permanently, for data isolation or regulatory compliance reasons.

## [Authentication](Azure-IAS-SecuringIDs-AuthMethods)
EntraID allows three modes of authentication:
* [Password protection](Azure-IAS-SecuringIDs-AuthMethods#Passwords): self-service password reset; banned passwords; smart lockout
* [MFA (Two-Factor or Multi-Factor Authentication)](Azure-IAS-SecuringIDs-AuthMethods#MFA)
* [Passwordless Authentication](Azure-IAS-SecuringIDs-AuthMethods#Passwordless) -- three forms of it, discussed in the [Authentication Methods article](Azure-IAS-SecuringIDs-AuthMethods#Passwordless)

EntraID includes support for [SSO](Azure-IAS-SecuringIDs-AuthMethods#SSO), which is best combined with [MFA](Azure-IAS-SecuringIDs-AuthMethods#MFA) or [passwordless](Azure-IAS-SecuringIDs-AuthMethods#Passwordless) authentication.

Internally, EntraID uses [OAuth2 and OpenID Connect](Azure-IAS-Identity-OAuth): [stateless](Azure-Implement-Architectures-Stateless), token-based protocols which assume Web connections and [zero trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust).

This contrasts with [Kerberos](https://en.wikipedia.org/wiki/Kerberos_(protocol)) and [NTLM](https://en.wikipedia.org/wiki/NTLM), the login methods used by [ActiveDirectory](Azure-IAS-IdentityTools-AD), which offer high performance and better backwards compatibility, but assume a trusted environment.

[Entra Domain Services](Azure-IAS-IdentityTools-EntraDomainServices) provides [ActiveDirectory](Azure-IAS-IdentityTools-AD)-like authentication in Entra ID, providing compatibility for legacy systems in [lift-and-shift](https://github.com/dkimball-km/km-sample/wiki/Azure-Implement-LiftShift) conversions.

### [Conditional Access](Azure-IAS-ConditionalAccess)
[Conditional Access](Azure-IAS-ConditionalAccess) looks at a wide variety of factors when an account tries to log in: not just username and password or other credentials, but also the device the login is coming from, the physical location of that device, the time of day, and other factors. This might result in Entra ID refusing a login attempt that appears to be perfect -- and so preventing a hacking attempt.

[Conditional Access](Azure-IAS-ConditionalAccess) is very much its own subject, discussed in [its own article](Azure-IAS-ConditionalAccess).

## Identity Management
An identity created in EntraID, or managed by it (when external identities and/or Entra Connect are in use), is called an Entra ID Identity.

### Managed Identities
A Managed Identity isn't "an identity that's managed by EntraID." Rather, it's a way that a workload -- something running on an Azure compute resource, whether a [VM](Azure-Implement-VMs) or [native compute](Azure-Implement-Native) -- can authenticate itself to another asset in your cloud estate, without having to present a password or other credentials.

This is a powerful tool, since it makes it much harder for an attacker to pretend to be this compute resource. But it's only possible if both the compute and the other resource it's communicating with are part of the same EntraID tenant.

Don't make the mistake of thinking that "a Managed Identity" is "any entity EntraID manages"! This will be on the AZ-900.

### [External Identities](Azure-IAS-IdentityTools-EntraExternalIDs)
These are discussed in [their own article](Azure-IAS-IdentityTools-EntraExternalIDs).

### Identity Governance
Identity governance is how you review and update existing identities, whether Managed Identities or otherwise. EntraID provides tools for this, especially for access reviews and entitlement management.

Access reviews let you discover accounts with too many privileges for their task ("excess privilege"), or with outdated privileges. These are particularly important for [external identities](Azure-IAS-IdentityTools-EntraExternalIDs), and for "guest users," meaning other accounts not part of your organization.

Entitlement management makes it easier to grant and revoke privileges for large numbers of accounts at once: to all accounts in a given category, or all that meet certain criteria. It also makes it easier to close accounts, and to ensure that they expire when they should.

Both access reviews and entitlement management are touched on in the AZ-900.

### Security Groups
EntraID identities are part of one or more Security Groups. Security Groups can be assigned EntraID permissions -- and RBAC permissions. For more on them, see the discussion of [RBAC and EntraID](Azure-IAS-IntraNetworkSecurity-RBAC#RBAC-and-Entra-ID).

## Management
### Application Management
Any standalone application -- whether one that Microsoft provides, or an external SaaS or on-premises application, or an aggregate of microservices in your cloud estate -- can delegate its identity and access management to EntraID.

This delegation is called application management. Application management is a deep subject, with so many subtleties that it's a career and a field of study in its own right. But for the AZ-900, this definition is all you need to know.

### [Device Management](Azure-IAS-IdentityTools-EntraID-DeviceManagement)
[Device management](Azure-IAS-IdentityTools-EntraID-DeviceManagement) was once simple: either a device was part of the tenant or it wasn't. But with [BYOD](https://en.wikipedia.org/wiki/Bring_your_own_device), device management has become complicated enough to deserve [its own article](Azure-IAS-IdentityTools-EntraID-DeviceManagement).

## Systems Integration
### [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC) Integration
Entra ID identities integrate with [Role-Based Access Control (RBAC)](Azure-IAS-IntraNetworkSecurity-RBAC) in the [Resource Manager](Azure-MgmtGov-ResourceManager). To a first approximation, EntraID tracks identities and groups, while RBAC gives them permission to do things in the cloud estate. [See that discussion.](Azure-IAS-IntraNetworkSecurity-RBAC#RBAC-and-Entra-ID)

### Entra Connect
Entra Connect can connect your on-premises ActiveDirectory to EntraID, in [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) estates.

On-premises Active Directory doesn't monitor sign-in behavior on its own, but Entra ID does, through its sub-service Entra ID Protection. When using Entra Connect, you'll be alerted of suspicious sign-on attempts to your on-premises servers, such as ones from unexpected locations or unknown devices.

Entra Connect will also synchronize user identities between Active Directory and Entra ID. This means that it synchronizes:
* User account
* Hashed password
* Group membership
* Device objects (optional)
* Certain attributes (optional)