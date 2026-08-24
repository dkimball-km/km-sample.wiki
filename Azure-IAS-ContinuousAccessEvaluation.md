# Continuous Access Evaluation
After an identity has signed in (and passed [Conditional Access](Azure-IAS-ConditionalAccess)' checks), Continuous Access Evaluation (CAE) takes responsibility for logging them out, or lowering their privileges, if necessary.

CAE is revocation-only. It can revoke access and end sessions, but not grant new privileges -- because granting a new privilege isn't an emergency situation, but revoking an existing one, for an identity that's currently logged in and active, normally is. If you're revoking privileges for a logged-in identity, it means that an active hacking attempt has been detected, or that something else alarming is going on.

CAE doesn't use [risk scores from Entra ID Protection](Azure-IAS-EntraIDProtection), not directly. Instead, when a session-relevant event occurs, [Entra ID](Azure-IAS-IdentityTools-EntraID) informs CAE, and CAE acts appropriately. Although these session-relevant events might be downstream of a risk score changing.

## Origins
Continuous Access Evaluation complements the older custom of giving an identity a timed login session.

Microsoft found that letting human users stay active for an hour at a stretch could be very insecure; but giving them shorter login sessions, requiring more frequent re-authentication, made users less productive without making estates more secure.

The solution was to combine long login sessions with CAE. When an identity's risk or permissions change, they can be logged out or their privileges reduced immediately. When all continues to be well, they can remain active much longer.

## Scope
CAE began as a solution to a problem human users were having, but it offers improved security for all identities in your estate -- because identities used purely by software or hardware can still be hacked.

CAE can interact with every type of identity in your estate: human-linked identities, automated identities used by services and applications, [managed identities](Azure-IAS-IdentityTools-EntraID#managed-identities) (automatic identities running on a compute resource, which don't have to present credentials to access other parts of the estate), and all other types. It will evict an identity of any type immediately if that identity is disabled, and limit the identity's activity if some of its privileges are removed.

## Some CAE Behaviors
If an administrator marks the identity as disabled, CAE will immediately log the user out.

If an administrator revokes one of the identity's privileges, CAE will immediately inform relevant applications (including [SaaS](CloudPhilosophy-TypesAndEstates#saas) programs like Outlook and SharePoint), so that they'll limit what the user can do.

If a user's IP address changes, Conditional Access can log them out, or force them to re-authenticate, possibly with [MFA](Azure-IAS-SecuringIDs-AuthMethods#mfa) or even as a [passwordless login](Azure-IAS-SecuringIDs-AuthMethods#mfa).