# OAuth
[OAuth](https://en.wikipedia.org/wiki/OAuth) is an industry-standard way of authorizing users online, over HTTP.

"Authorizing" is done one level down from "authentication." Users are [authenticated](Azure-IAS-SecuringIDs-AuthMethods) through OpenID Connect (OIDC), which is implemented on top of OAuth. Then OIDC, through OAuth, shares that the user has been authenticated. (In casual speech, OIDC and OAuth are routinely blurred together.)

[Microsoft Entra](Azure-IAS-IdentityTools-EntraID) uses OAuth2, as do most other systems implementing OAuth, including Amazon, Google, and most other large online organizations. This shared protocol makes [external identities](Azure-IAS-IdentityTools-EntraExternalIDs) easier to create and interact with.

OAuth2 doesn't share the assumptions of Kerberos and other LAN-based login methods, the methods used by [ActiveDirectory](Azure-IAS-IdentityTools-AD). For Active Directory use, Microsoft provides [Entra Domain Services](Azure-IAS-IdentityTools-EntraDomainServices), which provide an ActiveDirectory compatibility layer built on OAuth.

## Use Case
When you "sign in with Google," creating a [federated identity](Azure-IAS-IdentityTools-EntraExternalIDs) in the site you signed into, OAuth2 is at work under the hood. It sends the site the fact that you've been authenticated in Google, rather than sending it your Google password or even a hash of that password. If the site wants to know more, OAuth2 will tell Google to ask you for permission ("this app wants to view your basic profile info"), and will only send the information to the site if you approve.
