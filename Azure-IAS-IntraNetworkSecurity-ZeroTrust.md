# Zero Trust
Zero Trust is a design philosophy, implemented through several products. It assumes that your network has already been breached, and asks how it can defend assets within your network. This approach replaces the older perimeter-based model, where once you're past the gatekeeper, you're through the gates.

## Design principles
### Verify Explicitly
Use multiple data points, like those of [Azure Conditional Access](Azure-IAS-ConditionalAccess) and [Continuous Access Evaluation](Azure-IAS-ContinuousAccessEvaluation), when validating a user.

Have checkpoints guarding secure areas within the network, as well as checking credentials in the sign-in process.

### Use Least-Privilege Access
Use the design principles of Just-In-Time (JIT) and Just-Enough-Access (JEA).

Use risk-based adaptive policies: track a user's risk continually ([Continuous Access Evaluation](Azure-IAS-ContinuousAccessEvaluation) can do this), and deny newly-requested permission to high-value assets -- or even revoke existing permissions -- if risk spikes.

Use data protection: [encrypt data](Azure-IAS-Encrypt), and keep sensitive records in isolated [subnets](Azure-Networking-Subnets) or off your [VNets](Azure-Networking-VNets) entirely. Data masking isn't on the AZ-900, but it's very common in real life: a bank database will store the whole of a customer's account number and SSN, but will only show the last four digits of each to a teller.

Azure implements Least-Privilege Access through [Privileged Identity Management (PIM)](Azure-IAS-PrivilegedIdentityManagement) for JIT; through [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC); through [Conditional Access](Azure-IAS-ConditionalAccess) and [Continuous Access Evaluation](Azure-IAS-ContinuousAccessEvaluation), and through [Network Segmentation](Azure-Networking-IsolationAndSegmentation).

### Assume Breach
Limit potential impact; segment the users' access; use end-to-end encryption; use analytics.

Azure implements this principle through:

* [Network Isolation and Segmentation](Azure-Networking-IsolationAndSegmentation)
* Threat Analytics: [Microsoft Defender for Cloud](Azure-IAS-Defender), [Identity Protection](Azure-IAS-IdentityProtection)
* Continuous monitoring and automatic session revocation: [Continuous Access Evaluation](Azure-IAS-ContinuousAccessEvaluation)

## Example
Suppose that you sign in from an [unmanaged device](Azure-IAS-IdentityTools-EntraID-DeviceManagement) on a public network, in a system that defaults to [password-based authentication](Azure-IAS-SecuringIDs-AuthMethods#passwords).

[Identity Protection](Azure-IAS-IdentityProtection) evaluates your login risk; [Conditional Access](Azure-IAS-ConditionalAccess) looks at that login risk and at other factors, and decides what to do. It might not let you in at all; or it might require an [MFA challenge](Azure-IAS-SecuringIDs-AuthMethods#mfa), or even [passwordless authentication](Azure-IAS-SecuringIDs-AuthMethods#passwordless), which is naturally phishing-resistant, if available.

You might be refused access to sensitive areas of the system, because you signed in with an unmanaged device and a public network; you might need to log out and log back in through a [managed device](Azure-IAS-IdentityTools-EntraID-DeviceManagement).

If you want access to admin functions, you'll probably need to come back with a [managed device](Azure-IAS-IdentityTools-EntraID-DeviceManagement), and then go through [Privileged Identity Management (PIM)](Azure-IAS-PrivilegedIdentityManagement).

If you do something dubious and atypical during your session, [Continuous Access Evaluation](Azure-IAS-ContinuousAccessEvaluation) will catch it. It might revoke some of your privileges, or issue another login challenge, or end the session entirely.

If the system has been configured a little too aggressively, you might have to call the helpdesk to get the permissions you need. But if "you" are actually an attacker with stolen credentials, the helpdesk won't be an option, and so you won't get very far.