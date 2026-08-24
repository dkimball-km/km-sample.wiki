# Entra ID Protection
Entra ID Protection is an Azure-wide tool. It tracks the risk that a given identity might be compromised, looking not just at your estate, but at all Azure cloud estates, and Xbox Live as well. (People reuse passwords widely, so a leak in an unsupported game from 2014 can potentially result in an attacker gaining access to your hospital.)

It also looks at all other information it can glean from elsewhere on the Internet. And this isn't just automated security alerts from other clouds, and from other security services. Entra ID Protection incorporates the input of human staff working at Microsoft, who do research into new hacks and security issues full-time.

Entra ID Protection is most important when using [password-based](Azure-IAS-SecuringIDs-AuthMethods#passwords) or password-oriented [MFA](Azure-IAS-SecuringIDs-AuthMethods#mfa) authentication, but is still worth running for high-security [passwordless](Azure-IAS-SecuringIDs-AuthMethods#passwordless) accounts. If an attacker can somehow find a way to break in with a passwordless account, this is just as bad as breaking in with a hacked password. It might be worse, because passwordless accounts are generally more secure, and might be treated with more trust.

## Quantifying Risk
Entra ID Protection continually tracks any alarming things that happen with a given user account.

Does a login attempt reflect impossible travel? Is it coming from a known botnet? From a Tor endpoint? Or any number of other possible things. These are called "risk detections." Identifying specific risk detections is outside the AZ-900's scope.

Once these risk detections have been gathered, Entra ID Protection generates a risk score, which it subdivides into two categories:

### User Risk
The risk that the identity might be compromised.

### Sign-In Risk
The risk that this particular login attempt might be malicious.

If an identity is compromised, that doesn't guarantee that every login attempt is malicious. If a user's password has leaked somewhere on the dark web, that user might still be attempting to sign in honestly. They might not even know that their identity is compromised.

## Using Risk Scores
By itself, Entra ID Protection does nothing. But you can send the risk score it generates to [Conditional Access](Azure-IAS-ConditionalAccess) and [Continuous Access Evaluation](Azure-IAS-ContinuousAccessEvaluation), where it acts as a [signal](Azure-IAS-ConditionalAccess#signals). Based on this and other signals, these services might deny a login, or require MFA, or require a password reset or other security measures.

Entra ID Protection is particularly important for [Continuous Access Evaluation](Azure-IAS-ContinuousAccessEvaluation). If a user's risk score suddenly spikes, it makes sense to log them off immediately, even at the price of the work they're doing.