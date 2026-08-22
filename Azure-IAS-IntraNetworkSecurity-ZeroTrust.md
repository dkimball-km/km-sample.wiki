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

# An Analogy for Zero Trust
Imagine a castle, its drawbridge down and portcullis raised on a market day. A local peasant comes in with two covered baskets of vegetables on a pole. The guards recognize his face, but they still require him to stop at every visit, and show them what's in his baskets. This is a simple case of [Verify Explicitly](Azure-IAS-IntraNetworkSecurity-ZeroTrust#verify-explicitly); in a perimeter-only model of security, they would have recognized his face and waved him through.

Now our peasant has [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC)-based [Least Privileged Access](Azure-IAS-IntraNetworkSecurity-ZeroTrust#use-least-privilege-access) to the castle courtyard, where he can sell his produce to the castle cook, and barter with others selling their wares.

If his children are with him and no one's worried about spies, a guard might let them see the view from the walls or a tower, giving him Least Privileged Access there too. But the guard won't let him poke around in the tower and see how well it's provisioned.

Our peasant also won't be able to see the lord's bedchamber, or see the castle armory, no matter how politely he asks.

And the treasury? Not only does he have no chance of getting there, he doesn't even know where it is; neither do some of the castle's staff. The treasury is a [private endpoint](Azure-Networking-Endpoints#private-endpoint) in a different masonry [subnet](Azure-Networking-Subnets).

If it's an audience day, our peasant can go to the audience hall and petition the lord for redress, but he needs to have a credible petition to present, and he needs to submit to a search by the guards, to show that he's not carrying any weapons. This more demanding check is equivalent to [MFA](Azure-IAS-SecuringIDs-AuthMethods#mfa), another case of [Verify Explicitly](Azure-IAS-IntraNetworkSecurity-ZeroTrust#verify-explicitly). Our peasant is given [just-in-time access](Azure-IAS-IntraNetworkSecurity-ZeroTrust#use-least-privilege-access) to the audience hall, and will have to leave when the audience day is over, following the principle of [just enough access](Azure-IAS-IntraNetworkSecurity-ZeroTrust#use-least-privilege-access). (Notice how the different principles of Zero Trust interlock.)

[Assume Breach](Azure-IAS-IntraNetworkSecurity-ZeroTrust#assume-breach) is expressed by a third factor: throughout the visit, the guards are watching.

Imagine if our visiting peasant never unpacks his produce to sell, or if he insults the head cook instead of bargaining with him, or if he dumps out his produce and tramples on it. Imagine if he offers a guard a gift of more money than an ordinary peasant would even own, or sets out a bedroll under the eaves of the stables, or starts singing loudly and pretending that he's drunk.

None of this behavior is against manorial law, and it's not obvious why he's acting like this, but he's still on the lord's private property, so the guards are still going to evict him. [Defender for Cloud](Azure-IAS-Defender) will do the same, if a process starts behaving strangely.

Our peasant might not be trusted the next time he wants to come into the castle, or might not be able to make requests and have them granted so easily; the equivalent of [Identity Protection](Azure-IAS-IdentityProtection) running in the guards' heads will flag him as having elevated risk. (This part of the analogy is imperfect. A better fit would be a world where everyone who entered the castle wore concealing masks and robes, but stated their name and purpose to the guards.)

A guard will tell the lord or his castellan about the disturbance, in a manual equivalent of [Azure Monitor](Azure-MgmtGov-Tools-Monitor), and they might decide to tighten security all over the castle for a while. They might even change policies in the treasury, which is on its own subnet, but which the castle's administrators can still reach and reconfigure.