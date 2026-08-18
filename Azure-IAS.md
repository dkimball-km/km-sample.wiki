# What is IAS?
Azure groups the questions of identity management, access control, and security into a single overlapping category, IAS, Identity, Access, Security.

Identity is who the estate thinks you are, whether a person, a service, a workload, or a device. It's what the system gives you permission to do, and what it keeps you from doing.

Access is how the estate lets you in, using an identity that belongs to you.

Security is how the estate keeps bad actors from gaining access with the wrong identity; and how it keeps identities from having privileges they shouldn't.

IAS ensures that only the people and services that should be able to interact with your cloud estate, can interact with it; and that they can only interact with it in the ways that they're meant to. (Someone might have multiple forms of access at once; if you're running an online store, your employees will interact with it as customers too.)

## What Does It Consist Of?
IAS calls for the following tasks:

### [Network Controls: Securing your Network Perimeter](Azure-IAS-NetworkControls)
The first step of IAS is restricting how much an unknown, outside actor can do in your network. For that, you use [Network Controls](Azure-IAS-NetworkControls). But Network Controls (also called Network Access Controls and Access Controls) aren't just about communications between your cloud estate and things outside of it; they're also about restrictions within your estate. If two services never need to talk to each other directly, they can be placed in different [subnets](Azure-Networking-Subnets), and you no longer need to worry about a hack of one of these two services compromising the other.

Correct [API Management](Azure-Networking-Performance-APIManagement) is very important here, because a poorly-secured API, or one that can do more than it should within the system, is a very common attack vector.

### [Encryption and Key Management](Azure-IAS-Encrypt)
To secure your network or do anything else, you need secrets that an attacker can't acquire. You create and preserve these secrets with [Encryption and Key Management](Azure-IAS-Encrypt), ideally with the [Azure Key Vault](Azure-IAS-Encrpyt-KeyManagement#KeyVault) or managed by Microsoft itself.

Encryption is foundational for all of the other aspects of IAS: securing your network perimeter, managing identities, doing intra-network security, and operating Defender for Cloud. But the AZ-900 training materials only introduce it once they've introduced a use case for it, and this wiki follows their lead.

### [Identity Management](Azure-IAS-Identity)
This comes in two parts:
* [Tools for creating and maintaining identities](Azure-IAS-IdentityTools):
    * [EntraID](Azure-IAS-IdentityTools-EntraID)
    * The older [ActiveDirectory Domain Services](Azure-IAS-IdentityTools-AD)
    * [Entra Domain Services](Azure-IAS-IdentityTools-EntraDomainServices)
    * An option to integrate [external identities with EntraID](Azure-IAS-IdentityTools-EntraExternalIDs)
* [Securing Identity](Azure-IAS-SecuringIDs), meaning restricting an identity to the person it belongs to, while not burdening that person too heavily:
    * [Authentication Methods](Azure-IAS-SecuringIDs-AuthMethods)
    * [Azure Conditional Access](Azure-IAS-ConditionalAccess)

#### One Person Will Have Multiple Identities
This is an important point, worth remembering both for the AZ-900 and for generally reasoning about the cloud: one person will normally have multiple identities in a given cloud estate.

If you're a sysadmin at eBay who also shops there, for example, you use your sysadmin identity at work, and your customer identity at home.

You might also have multiple identities even while at work, normally working in a relatively low-privilege account to be able to do your job without risking a mistake turning catastrophic, but escalating to a high-privilege account when you need to.

#### Not Every Identity is a Person
Every user who logs into the system needs one or more identities. But many services will also have identities. So will batch jobs and other workloads, many autonomous devices (printers, for example), and connections from outside Azure: whether other parts of a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) or [multi-cloud](CloudPhilosophy-TypesAndEstates#multi-cloud) [estate](CloudPhilosophy-TypesAndEstates#cloud-estates), other clouds connected to your own (including, for example, your own Salesforce or Workday [SaaS](CloudPhilosophy-TypesAndEstates#saas) estate), or any other third-party automated systems that you give permission to be there.

And so, even as many people will have multiple identities, not every identity will have a person behind it.

But all of these identities must be secured with the same rigor. An attacker can pretend to be a printer, or a Salesforce estate, or an antivirus system, as easily as he can pretend to be a different human.

#### Each Identity Should Have Minimal Privileges
As part of the [Zero Trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust) principle of [Intra-Network Security](Azure-IAS-IntraNetworkSecurity), a given identity should be able to do what it needs to do, and nothing more.

But it should also be able to do what it needs to do and nothing less. If users are constantly asking for authorization to carry out routine parts of their jobs, this creates security risks. A user might be up to no good, and make a suspicious request that an administrator routinely clicks through; or a request might be filed out incorrectly or granted incorrectly, creating a weak point in the estate's defenses that goes undetected in the noise.

### [Intra-Network Security](Azure-IAS-IntraNetworkSecurity)
Originally, networks were secured only [at the perimeter](Azure-IAS-NetworkControls); once you were in, you were in.

Modern network design creates many obstacles, checkpoints, and restrictions within a network, governed by the principles of [Zero Trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust) and [Defense in Depth](Azure-IAS-IntraNetworkSecurity-DefenseInDepth).

The specific tools are discussed in the [Intra-Network Security](Azure-IAS-IntraNetworkSecurity) article.

Note that the philosophy of [Isolation and Segmentation](Azure-Networking-IsolationAndSegmentation) in [network](Azure-Networking) design, implemented through prudent use of [subnets](Azure-Networking-Subnets), is in some ways an aspect of intra-network security. A careful use of that philosophy makes a network much easier to secure.

### [Microsoft Defender for Cloud](Azure-IAS-Defender)
This standalone service is much more powerful than the desktop Windows Defender; it can even detect active intruders and expel them from the system. Its abilities and configuration options are discussed -- to the limited extent appropriate for the AZ-900 -- in [its article](Azure-IAS-Defender).

## Why is It Complex?
While simple in theory, IAS is very complex in practice, because this is the only adversarial part of the Azure cloud.

In compute and storage, networking and integration, and in management and governance, the objective is to go from nothing to something. To take what previously existed and refine it, creating new possibilities. More access, more functionality, more possibilities, are always better. Once a solution is found, it tends to be stable, acting as a foundation for new ideas rather than something to be challenged and replaced. Stanford demonstrated mice, windowing, and hypertext [in 1968](https://en.wikipedia.org/wiki/The_Mother_of_All_Demos). IP, the most foundational part of Internet communications, hasn't changed since 1975, except to add more addresses in IPv6. TCP/IP has been a standard since 1982.

But IAS is about resisting human opponents with malign intent, whether they're hackers seeking to foul up your system for fun, or people seeking to enrich themselves at your and your customers' expense, or even hostile state actors. In such an environment, a solution might have to be abandoned entirely because adversaries have figured it out. Or it might have to be elaborated on heavily. The Gauls were unable to break [Caesar's cipher](https://en.wikipedia.org/wiki/Caesar_cipher), which had 25 possibilities; but as early as 1997, [72 quadrillion possibilities were not enough](https://en.wikipedia.org/wiki/DESCHALL_Project).

Within the Azure cloud, this evolutionary process can be seen most clearly in [Intra-Network Security](Azure-IAS-IntraNetworkSecurity), and in the ever-evolving question of [authentication methods](Azure-IAS-SecuringIDs-AuthMethods).

## Overlapping Subjects
IAS naturally has a close overlap with [Management and Governance](Azure-MgmtGov). It also overlaps with [Networking](Azure-Networking), and to a lesser extent with [Integration](Azure-Integration).

In Management and Governance, the [Azure Monitor](Azure-MgmtGov-Tools-Monitor), [Azure Advisor](Azure-MgmtGov-Tools-Advisor), and [Azure Policy](Azure-MgmtGov-Policy) are particularly important for IAS purposes.

Within networking, [subnets](Azure-Networking-Subnets), the ability to [filter network traffic](Azure-Networking-Filtering), and the principle of [Isolation and Segmentation](Azure-Networking-IsolationAndSegmentation) are particularly relevant for IAS. [Network Controls](Azure-IAS-NetworkControls) are a purely IAS concern, but they're an aspect of IAS implemented entirely within networking.

The most important part of Integration for IAS purposes is [API Management](Azure-Networking-Performance-APIManagement), which is also an aspect of networking.