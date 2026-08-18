# EntraID
EntraID is Microsoft's cloud-based identity and access service. It can be used both to sign in to your cloud estate, and to sign into Microsoft-provided [SaaS](CloudPhilosophy-TypesAndEstates#saas) cloud applications, like Microsoft 365 (formerly Office365).

EntraID is so strongly [PaaS](CloudPhilosophy-TypesAndEstates#paas) that it's almost [SaaS](CloudPhilosophy-TypesAndEstates#saas) itself. You control the accounts, while Microsoft provides the software and keeps it running.

Microsoft's online services -- Microsoft 365, Office 365, Azure itself, Microsoft Dynamics CRM Online -- already use EntraID.

## Services Provided
EntraID provides:

### [Authentication](Azure-IAS-SecuringIDs-AuthMethods)
This includes:

[Two-Factor Authentication](Azure-IAS-SecuringIDs-AuthMethods#MFA)

[Password protection](Azure-IAS-SecuringIDs-AuthMethods#Passwords): self-service password reset; banned passwords; smart lockout

### [SSO](Azure-IAS-SecuringIDs-AuthMethods#SSO)

### [Conditional Access](Azure-IAS-ConditionalAccess)
[Conditional Access](Azure-IAS-ConditionalAccess) looks at a wide variety of factors when an account tries to log in: not just username and password or other credentials, but also the device the login is coming from, the physical location of that device, the time of day, and other factors. This might result in Entra ID refusing a login attempt that appears to be perfect -- and so preventing a hacking attempt.

[Conditional Access](Azure-IAS-ConditionalAccess) is very much its own subject, discussed in [its own article](Azure-IAS-ConditionalAccess).

### Managed Identities
An identity created in EntraID, or managed by it (when external identities and/or Entra Connect are in use), is called a Managed Identity.

### [External Identities](Azure-IAS-IdentityTools-EntraExternalIDs)
These are discussed in [their own article](Azure-IAS-IdentityTools-EntraExternalIDs).

### Identity Governance
Identity governance is how you review and update existing identities. EntraID provides tools for this, especially for access reviews and entitlement management.

Access reviews let you discover accounts with too many privileges for their task ("excess privilege"), or with outdated privileges.

Entitlement management makes it easier to grant and revoke privileges for large numbers of accounts at once: to all accounts in a given category, or all that meet certain criteria. It also makes it easier to close accounts, and to ensure that they expire when they should.

Both access reviews and entitlement management are touched on in the AZ-900.

### Application Management
Any standalone application -- whether one that Microsoft provides, or an external SaaS or on-premises application, or an aggregate of microservices in your cloud estate -- can delegate its identity and access management to EntraID.

This delegation is called application management. Application management is a deep subject, with so many subtleties that it's a career and a field of study in its own right. But for the AZ-900, this definition is all you need to know.

### Device Management
Device management includes restricting logins so that they can only come from registered devices; and further restricting them so that a user can only log in from a device that's not just registered to EntraID, but is also registered as belonging to them personally -- as associated with this identity. (But remember that an identity [isn't necessarily a person](Azure-IAS-Identity#what-is-and-isnt-an-identity).)

More robust, detailed device management can be done through [Intune](https://learn.microsoft.com/en-us/intune/fundamentals/what-is-intune), the Microsoft Endpoint Manager, which is outside the scope of the AZ-900.

## Entra Connect
Entra Connect can connect your on-premises ActiveDirectory to EntraID, in [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) estates.

On-premises Active Directory doesn't monitor sign-in behavior on its own, but Entra ID does, through its sub-service Entra ID Protection. When using Entra Connect, you'll be alerted of suspicious sign-on attempts to your on-premises servers, such as ones from unexpected locations or unknown devices.

Entra Connect will also synchronize user identities between Active Directory and Entra ID. This means that it synchronizes:
* User account
* Hashed password
* Group membership
* Device objects (optional)
* Certain attributes (optional)

## Passwordless Authentication
Microsoft Entra supports three forms of passwordless authentication, discussed in the [Authentication Methods article](Azure-IAS-SecuringIDs-AuthMethods#Passwordless).