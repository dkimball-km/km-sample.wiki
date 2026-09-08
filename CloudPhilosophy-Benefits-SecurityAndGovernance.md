# Security
The art of protecting systems from outside threats.

# Governance
The art of managing and controlling systems, enforcing internal standards.

# Why are these two together?
"Security and governance" is a standard term in cloud architectures. "Security" means protecting systems; "Governance" means controlling them. (Put slightly differently, Governance determines what should happen, and Security determines that what should happen is what does happen.)

Security and governance have only so much to do with each other, conceptually speaking; but they live under the same umbrella for good reason: these are administrative tasks, unrelated to your business logic. Every organization has to do these tasks, but no organization can use them as its differentiators; and so, no one has a reason to reinvent these particular wheels.

Also, poor governance creates security risks. Imagine a database contains personally-identifying health information, which could be called both PII and PHI. It's [tagged](Azure-MgmtGov-Organization-Tagging) PII and is unencrypted. If the software only has a rule that databases tagged PHI must be encrypted, this database will remain unencrypted, and so will remain vulnerable to an attacker.

# Sub-Tasks of Security and Governance
The boundaries of "security" and "governance" can be blurry. Good governance enables good security; many tasks are security and governance at the same time. Important sub-tasks of the Security and Governance pillar include:

## [Network Security](Azure-IAS)
Includes both the familiar access-based security (who can log in, when, from what device; and what they need to present), and [Intra-Network Security](Azure-IAS-IntraNetworkSecurity), the process of fortifying the internals of the network. A user might only be able to see certain parts of the network; his privileges will be limited, and might be elevated only by passing a new credential check; logins might be required for subsystems. Both access-based and intra-network security are substantial subjects of their own, discussed in depth at the links provided.

Network security is informed by two design philosophies, [Zero Trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust) and [Defense in Depth](Azure-IAS-IntraNetworkSecurity-DefenseInDepth).

## External Threat Protection
DDOS protection, and other protection against external threats. When using a public cloud, this will be handled by the cloud provider themselves -- and they do it very well, with full departments dedicated to DDOS prevention, using hardware, software, and approaches that most organizations would have no reason to reinvent, and wouldn't have the money to deploy.

In Azure, [Microsoft Defender for Cloud](Azure-IAS-Defender) and Microsoft Sentinel (which is out of scope for the AZ-900) are the main sources of external threat protection, but many other things, even network architecture decisions like [effective filtering](Azure-Networking-Filtering) and [Isolation and Segmentation](Azure-Networking-IsolationAndSegmentation), can contribute.

Azure's DDOS protection is always on, for all public [endpoints](Azure-Networking-Endpoints). A higher level of DDOS protection is available if desired.

## Network Robustness
Network robustness is a property of the Azure cloud as a whole, rather than any particular service within it. Much of it comes from the cloud's physical architecture: the locations of its data centers, the routes of its fiber-optic cables, the way in which the Azure [network backbone](Azure-PhysicalImplementation#Network-Backbone) is isolated, both physically and through software, from the wider Internet.

And it's tremendously valuable. The cloud markets itself as constantly changing in response to a volatile world, but what it really provides is a stable, robust, reliable platform.

## Patching and Updating
Of both the OS and the software. This is an important but often burdensome task; the [PaaS](CloudPhilosophy-TypesAndEstates#PaaS) software architecture largely evolved to streamline patching.

## Standards and Configuration
The ability to set standards and change configurations software-wide (even in multicloud situations, using [Azure Policy](Azure-MgmtGov-Policy) and [Azure Arc](Azure-MgmtGov-Tools-Arc)).

This can automatically mandate encryption, and build in other compliance policies. It can set VM sizes, enforce [tagging](Azure-MgmtGov-Organization-Tagging), and enforce network rules.

## Auditing and Remediation
Auditing, and followup remediations in response to what auditing might find. This is how you find out whether or not your governance standards are being followed.

Sub-tasks include finding drift and misconfigurations, detecting suspicious activity, and carrying out remediations.

Regulatory compliance, discussed just below, is typically implemented through the Auditing and Remediation sub-task. Enforcing compliance regulations, and proving that they're being enforced, are vital tasks for any organization with compliance rules to be followed.

[Activity Logs](Azure-MgmtGov-Tools-Portal#activity-logs) in [Azure Portal](Azure-MgmtGov-Tools-Portal) are the most important tool for Auditing and Remediation, but [Microsoft Defender for Cloud](Azure-IAS-Defender) provides auditing information as well.

Azure also allows auditing of several [storage service types](Azure-StorageTypes), but this is a separate concern from security-related auditing.

## Regulatory Compliance
A very important task, that often shapes the decisions made in all other security and governance domains.

HIPAA is one of many compliance regimens that a system might find itself under. Azure provides compliance software: templates and dashboards, automatic evidence collection, and even "policy packs" for different regions. This is one more of those non-differentiating tasks, that using a public cloud allows you to outsource!

Compliance is not itself security, but successful compliance typically reduces your attack surface for security breaches; while compliance failures and security failures tend to occur in close proximity to each other.

## [Tagging](Azure-MgmtGov-Organization-Tagging)
Tagging is one of the key tools that allows all of these tasks to be done.

# How Cloud Services Help
Cloud providers provide centralized tools for these necessary-but-commodity tasks. None of them want to leave you logging in to multiple systems, manually updating config files and passwords and the like.

Cloud providers also provide templates for these changes, and dashboards to show their status. PaaS and SaaS systems will handle many of these tasks themselves. SaaS does almost all of them; only user access controls, and the business-logic level of auditing, remain with the customer.

Microsoft provides a wide variety of tools for Security and Governance concerns:
* [Identity, Access, Security](Azure-IAS) tools; the entire section is worth exploring.
* [Azure Policy](Azure-MgmtGov-Policy) to handle governance in the Azure cloud
* [Azure Arc](Azure-MgmtGov-Tools-Arc) for hybrid-cloud and multicloud governance
* [Resource Manager](Azure-MgmtGov-ResourceManager) for intra-network security and permissions
* [Microsoft Defender for Cloud](Azure-IAS-Defender) and Microsoft Sentinel (which is out of scope for the AZ-900) for security of all sorts (including active measures, detecting and expelling intruders who've broken into your network)
* [Azure Advisor](Azure-MgmtGov-Tools-Advisor) to suggest possible improvements and spot governance problems

## [Distribution of Responsibilities](CloudPhilosophy-SharedResponsibility)
[SaaS](CloudPhilosophy-TypesAndEstates#SaaS) and [PaaS](CloudPhilosophy-TypesAndEstates#PaaS) put more of these tasks into the cloud provider's hands, while [IaaS](CloudPhilosophy-TypesAndEstates#IaaS) puts most of them in the customer's, even the question of patching and upgrading OSes.

# Further Reading
For the details of how Azure implements these tasks, see [Identity, Access, Security](Azure-IAS) and [Azure Management and Governance](Azure-MgmtGov).