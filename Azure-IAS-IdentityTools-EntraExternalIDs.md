# External Identities for EntraID
External identities are ones that come from outside your [EntraID](Azure-IAS-IdentityTools-EntraID) tenant.

This most often means identities derived from other clouds in a [multi-cloud](CloudPhilosophy-TypesAndEstates#multi-cloud) environment. But if you've ever logged in to a service with Google, you've created an external identity in that service -- a subset of external identities called "federated identity."

## Why to Use Them?
External IDs streamline access across multiple systems. This isn't [SSO](Azure-IAS-SecuringIDs-AuthMethods#SSO), but it's related.

They also streamline administration. When an account is disabled in its home system -- such as when an employee leaves the organization -- it becomes unable to log in to yours, even if you haven't disabled the account yet. Leaving them fully able to enter your system after they left their home system would be a security risk.

Other changes to an account in the external system in question will also propagate to your system too.

## Capabilities
External identities have three use cases that don't overlap very strongly:

### B2B Collaboration
Allows people to sign into applications with an existing login from somewhere else. A "guest user" account appears in the application. If the account is disabled in its home system, it becomes unable to log in to yours as well.

This works with applications that your cloud estate implements; with services the Azure cloud provides; and with [SaaS](CloudPhilosophy-TypesAndEstates#saas) apps.

It's the original form of Entra External ID.

### B2B Direct Connect
Connects two Entra tenants in the Azure cloud, so that a user authenticated in one of the tenants is also authenticated in the other.

No guest accounts are created; an Entra ID from one tenant is valid in the other. But access to resources in a tenant is still granted by that tenant's sysadmins, and the connection can be removed from either side.

Two Direct Connect tenants can have shared Teams channels created, but the rest of access control remains with the individual tenants. (If First Bank and Trust connects to Second State Bank, and Second State Bank doesn't give any access to First Bank and Trust users, First Bank and Trust can still create Teams channels shared with Second State Bank.)

This is a new form of Entra External ID, and Microsoft is seeking to make it supersede B2B Collaboration.

A cloud estate will sometimes have multiple Entra ID tenants, and they might not all be integrated with each other through B2B Direct Connect, especially if compliance or data-isolation concerns exist.

### Entra External ID for Customers
Provides federated customer identities; distinct from the B2B tools, which provide workforce identities.

Limited to to programs that you build yourself, in your cloud estate. It doesn't extend sign-on to third-party [SaaS](CloudPhilosophy-TypesAndEstates#saas) apps, nor to other tenants.

There was another service that offered similar functionality, called Azure AD B2C. It was closed to new customers in May 2025, but it remains available for its established customers, and is still being supported and maintained.