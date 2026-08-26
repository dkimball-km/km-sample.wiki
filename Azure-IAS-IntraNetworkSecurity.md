# Intra-Network Security
Intra-network security is the activity of securing a network against its authorized, legitimate users.

This is about being wary of your users (and of intruders who have successfully spoofed them), but it's also about making it harder for them to make mistakes. In practice, in everyday use, mistake prevention is the main role of intra-network security.

Intra-network security needs to be balanced against the convenience and ease of use offered by design principles like [Single Sign-On (SSO)](Azure-IAS-Identity-SSO).

## History
Intra-network security increases safety by reducing functionality.

Originally, that tradeoff between safety and functionality was simple. The only way to access a computer was to sit at one of its physical terminals; those physical terminals were within secure buildings; so if you were physically sitting at a terminal, you were already verified, and you could do whatever you liked.

When networks began to be developed, allowing computers to be accessed from offsite, security had to be developed with them. Networks were initially only secured [at the perimeter](Azure-IAS-NetworkControls); once you were in, you were in.

But it was soon discovered that not everyone in a network should be free to do the same things. A verified user might be a hacker who had guessed a password; or they might be a legitimate user with a hostile agenda. Or they might be someone making a mistake, making a change in one place where they thought they were making it somewhere else.

If you forbade users from doing anything that they wouldn't do on purpose, you made the system safer and easier for everyone.

Even sysadmins, who have to be given permission to do any possible task in the system, discovered that they were better off running as an ordinary account in normal times. They would [elevate themselves](Azure-IAS-PrivilegedIdentityManagement) to having universal permissions -- "running as root," in Unix terms -- only briefly, to carry out particular tasks.

Intra-network security takes this idea of accounts with limited permissions, and translates it into LANs and the cloud. 

## Philosophies
Intra-network security is guided by three philosophies:

[Zero Trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust) assumes that the network has already been breached -- that your [network controls](Azure-IAS-NetworkControls) and [identity management](Azure-IAS-Identity) have already been defeated -- and asks how the network's valuable contents can still be secured.

[Defense in Depth](Azure-IAS-IntraNetworkSecurity-DefenseInDepth) creates multiple layers of protection around your most valuable data, complementing [Zero Trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust).

[Isolation and Segmentation](Azure-Networking-IsolationAndSegmentation), in [network](Azure-Networking) design, makes Zero Trust and Defense in Depth easier to achieve. An intruder who can't even see an asset, can't access it.

## Tools
To achieve intra-network security, Azure offers the following tools:
* [Conditional Access](Azure-IAS-ConditionalAccess)
* [Role-Based Access Control (RBAC)](Azure-IAS-IntraNetworkSecurity-RBAC), implemented through [Resource Manager](Azure-MgmtGov-ResourceManager); part of [Management and Governance](Azure-MgmtGov) as well as Intra-Network Security
* [Network Isolation and Segmentation](Azure-Networking-IsolationAndSegmentation), achieved through [subnets](Azure-Networking-Subnets).
* [Entra ID Protection](Azure-IAS-EntraIDProtection)
* [Privileged Identity Management](Azure-IAS-PrivilegedIdentityManagement)
* [Continuous Access Evaluation](Azure-IAS-ContinuousAccessEvaluation), related to [Conditional Access](Azure-IAS-ConditionalAccess)