# Azure Conditional Access
Conditional Access goes beyond [authentication methods](Azure-IAS-SecuringIDs-AuthMethods), and allows [Entra ID](Azure-IAS-IdentityTools-EntraID) to grant or deny access to the estate, or to specific resources within it, based on identity signals.

This is a large part of how Azure implements [Zero Trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust). When all is going well, Conditional Access helps to protect critical assets, while not creating trouble and overhead for legitimate users.

## Signals
During sign-in, Conditional Access gathers signals from user behavior.

Signals are information about the user that go beyond what they have, what they know, and even who they are. Where is this user? What device are they requesting access from? Is this during the user's normal active hours?

Signals can also include things like the known riskiness of the user's profile, the compliance status of the device, and the sensitivity of what they're trying to get into.

Signals are extremely customizable to suit a given tenant's needs, and to suit the tenant's compliance regimen. You'll normally have one set of Conditional Access signals per Entra ID tenant, not one set shared across all of your estate.

## Enforcement
With these signals, Conditional Access decides how to treat this user: let them log in immediately; or require MFA; or block access entirely; or require other login approaches: accepting Terms of Use on login; requiring a passwordless login; impose session controls; limit access to one or another part of the system; and various other things.

Applying this decision is called enforcement.

## Continuous Access Evaluation
Even after sign-in, Conditional Access remains active. It re-evaluates risk during a user's session, and can force re-login or other authentication enhancements in the middle of a session. This is called Continuous Access Evaluation.

## Use Cases
### Conditional Access and [Passwordless Authentication](Azure-IAS-SecuringIDs-AuthMethods#passwordless)
It's obvious that Conditional Access is valuable when you're running a [password-based](Azure-IAS-SecuringIDs-AuthMethods#passwords) or an [MFA](Azure-IAS-SecuringIDs-AuthMethods#mfa) tenant, and want to increase its security.

But it has use cases in passwordless tenants, which can still be hacked. A passwordless tenant might want to say that you can only access a particularly sensitive part of the estate if you logged in from a desktop in the corporate office. It might require a re-authentication mid-session if a user starts to do something risky. It might exclude logins from unmanaged devices at certain times, or from certain places.

Conditional Access can also be set up to require MFA, or passwordless authentication, in a system that's normally content with username and password -- but only if risk signals point to this.

### Conditional Access and Customers
Conditional Access has a role for your organization's customers as well as its employees, because customers get hacked too. If a customer apparently tries to log in to a brokerage account in the middle of the night, from the other side of the planet, you, your customer, and FINRA will all be happier if Conditional Access stops them.

### Other Use Cases
Require extra authentication for administrators; or for people connecting from outside known-trustworthy locations; or for [external identities](Azure-IAS-IdentityTools-EntraExternalIDs).

Limit access to certain client applications. You might require e-mail connections to come through logging in to the e-mail application, for example.

Only allow logins from [managed devices](Azure-IAS-IdentityTools-EntraID-DeviceManagement).

Block access based on location or device, even when credentials are sound. You can enforce a rule, for example, that even if you know a user's username and password, and you can receive a text message sent to that user's phone, you can't log in from a country where the company doesn't even have offices.

You can also enforce login IP ranges, can block regions more finely or coarsely than countries, and can use risk-based location detection. You can detect impossible travel, or unfamiliar sign-in properties.