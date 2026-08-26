# Identity Management
Identity Management is the process of creating, maintaining, and removing accounts in your cloud estate; giving them permissions; and denying them permissoins.

# What Is and Isn't an Identity?
An identity is who or what the estate thinks you are, whether a person, a service, a workload, or a device. It's what the estate gives you permission to do, and what it keeps you from doing.

And be warned, "an identity" isn't "a person":

## One Person Will Have Multiple Identities
This is an important point for the AZ-900: one person will normally have multiple identities in a given cloud estate.

If you're a sysadmin at eBay who also shops there, for example, you use your sysadmin identity at work, and your customer identity at home.

You might have multiple identities even while at work. You might normally work in a low-privilege account, to do your ordinary tasks without risking a mistake turning catastrophic, but have the option to [elevate](Azure-IAS-PrivilegedIdentityManagement) to higher privilege necessary.

## Not Every Identity is a Person
Every user who logs into the system needs one or more identities. But many services will also have identities. So will batch jobs and other workloads, many autonomous devices (printers, for example), and connections from outside Azure: whether other parts of a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) or [multi-cloud](CloudPhilosophy-TypesAndEstates#multi-cloud) [estate](CloudPhilosophy-TypesAndEstates#cloud-estates), other clouds connected to your own (including, for example, your own Salesforce or Workday [SaaS](CloudPhilosophy-TypesAndEstates#saas) estate), or any other third-party automated systems that you give permission to be there.

And so, even as many people will have multiple identities, not every identity will have a person behind it.

But all of these identities must be secured with the same rigor. An attacker can pretend to be a printer, or a Salesforce estate, or an antivirus system, as easily as he can pretend to be a different human.

# Each Identity Should Have Minimal Privileges
As part of the [Zero Trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust) principle of [Intra-Network Security](Azure-IAS-IntraNetworkSecurity), a given identity should be able to do what it needs to do, and nothing more.

But it should also be able to do what it needs to do and nothing less. If users are constantly asking for authorization to carry out routine parts of their jobs, this creates security risks. A user might be up to no good, and make a suspicious request that an administrator routinely clicks through; or a request might be filed out incorrectly or granted incorrectly, creating a weak point in the estate's defenses that goes undetected in the noise.

# Aspects of Identity Management

## [Creating and Maintaining Identities](Azure-IAS-IdentityTools)
This is a straightforward task: creating accounts, idling them, disabling and deleting them. Azure offers a variety of tools:
* [EntraID](Azure-IAS-IdentityTools-EntraID)
* The older [ActiveDirectory](Azure-IAS-IdentityTools-AD), for the on-premises parts of [hybrid estates](CloudPhilosophy-TypesAndEstates#hybrid-cloud)
* [Entra Domain Services](Azure-IAS-IdentityTools-EntraDomainServices)
* An option to integrate [external identities with EntraID](Azure-IAS-IdentityTools-EntraExternalIDs)

## [Securing Identity](Azure-IAS-SecuringIDs)
This is the more delicate task of ensuring that an identity can only be used by its proper owner, while not burdening that proper owner too heavily. It has two aspects:
* [Authentication Methods](Azure-IAS-SecuringIDs-AuthMethods)
* [Azure Conditional Access](Azure-IAS-ConditionalAccess)