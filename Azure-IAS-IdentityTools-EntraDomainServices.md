# Entra Domain Services
Entra Domain Services is a bridge between a legacy system that expects [ActiveDirectory](https://github.com/dkimball-km/km-sample/wiki/Azure-IAS-IdentityTools-AD) -- or a similar service, something that provides Kerberos, NTLM, and/or LDAP authentication -- and Entra ID, which supports OAuth2 and OpenID Connect.

This is a [PaaS](CloudPhilosophy-TypesAndEstates#paas) service; backups and encryption are handled by Azure automatically.

## A Domain Controller in the Cloud
Entra Domain Services acts as a [domain controller](https://en.wikipedia.org/wiki/Domain_controller) in the cloud: a server that manages all accounts and privileges in the cloud, and approves or denies requests to access particular resources by particular actors. It's particularly important when doing a [lift-and-shift](https://github.com/dkimball-km/km-sample/wiki/Azure-Implement-LiftShift) of a legacy system, taking on the role that the [Active Directory](https://github.com/dkimball-km/km-sample/wiki/Azure-IAS-IdentityTools-AD) domain controller had offline.

Entra Domain Services provides the same integration benefits that [Entra Connect](Azure-IAS-IdentityTools-EntraID#entra-connect) provides for [Active Directory](https://github.com/dkimball-km/km-sample/wiki/Azure-IAS-IdentityTools-AD), and can carry over preexisting accounts, credentials, and groups. It does not replace [Entra ID](Azure-IAS-IdentityTools-EntraID) or [Active Directory](https://github.com/dkimball-km/km-sample/wiki/Azure-IAS-IdentityTools-AD).

## Limited Functionality
Entra Domain Services updates itself from Entra ID, but it can't update Entra ID in turn.

You also can't make direct changes to Entra Domain Services' content; you have to update Entra ID, and have the information populate from it. Information coming from [ActiveDirectory](Azure-IAS-IdentityTools-AD), in a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) will make two hops: first to Entra ID, then to Entra Domain Services from it.

## Supported Protocols
Kerberos, NTLM, LDAP (a lightweight way of sharing directory information and other public data, which can enforce permissions by checking a user against what it knows that they can do), LDAPS (secure LDAP).