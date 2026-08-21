# SSO
Single Sign-On, or SSO, is the design principle that once a user has signed in, they can access multiple trusted applications.

This principle is obviously in tension with [defense in depth](Azure-IAS-IntraNetworkSecurity-DefenseInDepth), as implemented by [Conditional Access](Azure-IAS-ConditionalAccess). It's not safe in purely [password-based](Azure-IAS-SecuringIDs-AuthMethods#passwords) systems, since if an attacker obtains a user's password, they can now do whatever that user can do.

But SSO reduces "password sprawl," which reduces both the risk of a password or other credential leaking, and the risk of a legitimate account getting locked out. Locking someone out isn't as bad as a password leaking, but it's still bad; the user is idle while still being paid, and a helpdesk tech has to set other tasks aside to fix this problem.

[Entra ID](Azure-IAS-IdentityTools-EntraID) strongly encourages combining SSO with [MFA](Azure-IAS-SecuringIDs-AuthMethods#MFA) or [passwordless](Azure-IAS-SecuringIDs-AuthMethods#passwordless) authentication.

## Use Case
In the pre-SSO password-based world, a user arriving to begin their day's work would need to sign in to their e-mail account, Teams, and their line-of-business app, each with a different password. With SSO, one password -- or, more realistically, one [MFA](Azure-IAS-SecuringIDs-AuthMethods#MFA) or [passwordless](Azure-IAS-SecuringIDs-AuthMethods#passwordless) authentication -- gets them into all three.
