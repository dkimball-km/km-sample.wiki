# Security
The art of protecting systems from outside threats.

# Governance
The art of managing and controlling systems, enforcing internal standards.

# Why are these two together?
"Security and governance" is a standard term in cloud architectures. "Security" means protecting systems; "Governance" means controlling them.

Security and governance have only to much to do with each other, conceptually speaking; but they live under the same umbrella for good reason: these are administrative tasks, unrelated to your business logic. Every organization has to do these tasks, but no organization can use them as its differentiators; and so, no one has a reason to reinvent these particular wheels.

Also, poor governance creates security risks. Imagine a database contains personally-identifying health information, which could be called both PII and PHI. It's [tagged](Azure-MgmtGov-Organization-Tagging) PII and is unencrypted. If the software only has a rule that databases tagged PHI must be encrypted, this database will remain unencrypted, and so will remain vulnerable to an attacker.

# Sub-Tasks
The boundaries of "security" and "governance" can be blurry. Good governance enables good security; many tasks are security and governance at the same time. Important sub-tasks of the Security and Governance pillar include:

## [Network Security](Azure-IAS)
Includes both the familiar access-based security (who can log in, when, from what device; and what they need to present), and [Intra-Network Security](Azure-IAS-IntraNetworkSecurity), the process of fortifying the internals of the network. A user might only be able to see certain parts of the network; his privileges will be limited, and might be elevated only by passing a new credential check; logins might be required for subsystems. Both access-based and intra-network security are substantial subjects of their own, discussed in depth at the links provided.

## External Threat Protection
DDOS protection, and other protection against external threats. When using a public cloud, this will be handled by the cloud provider themselves -- and they do it very well, with full departments dedicated to DDOS prevention, using hardware, software, and approaches that most organizations would have no reason to reinvent, and wouldn't have the money to deploy.

In Azure, [Microsoft Defender for Cloud](Azure-IAS-Defender) and [Microsoft Sentinel](Azure-IAS-Sentinel) are the main sources of external threat protection, but many other things, even network architecture decisions, can further contribute.

## Network Robustness
This is a property of the Azure cloud as a whole, rather than any particular service within it. And it's tremendously valuable. The cloud markets itself as constantly changing in response to a volatile world, but what it really provides is a stable, robust, reliable platform.

## Patching and Updating
Of both the OS and the software. This task was one of the reasons PaaS evolved.

## Standards and Configuration
The ability to set standards and change configurations software-wide (even in multicloud situations, using [Azure Policy](Azure-MgmtGov-Policy) and [Azure Arc](Azure-MgmtGov-Tools-Arc)). This can automatically mandate encryption, and build in other compliance policies. It can set VM sizes, enforce [tagging](Azure-MgmtGov-Organization-Tagging), and enforce network rules.

## Auditing and Remediation
Auditing, and followup remediations in response to what auditing might find.

Finding drift and misconfigurations; detecting suspicious activity; carrying out remediations. Enforcing compliance regulations, and proving that they're being enforced.

[Activity Logs](Azure-MgmtGov-Tools-Portal-ActivityLogs) in [Azure Portal](Azure-MgmtGov-Tools-Portal) are the most important auditing tool, but [Microsoft Defender for Cloud](Azure-IAS-Defender) provides auditing information as well.

Azure also allows auditing of several [storage service types](Azure-StorageTypes), but this is a separate concern from security-related auditing.

## Regulatory Compliance
A very important task, that often shapes the decisions made in all other security and governance domains.

HIPAA is one of many compliance regimens that a system might find itself under. Azure provides compliance software: templates and dashboards, automatic evidence collection, and even "policy packs" for different regions. This is one more of those non-differentiating tasks, that using a public cloud allows you to outsource!

## [Tagging](Azure-MgmtGov-Organization-Tagging)
One of the key tools that allows all of these tasks to be done.

# How Cloud Services Help
All of these necessary-but-commodity tasks are easier when you have a one-stop shop for the whole of your cloud estate. You don't want to have to log in to multiple servers to change config files or synchronize passwords.

Cloud providers will provide templates for these changes, and dashboards to show their status. PaaS and SaaS systems will handle many of these tasks themselves. SaaS does almost all of them; only user access controls, and the business-logic level of auditing, remain with the customer.

## [Distribution of Responsibilities](CloudPhilosophy-SharedResponsibility)
[SaaS](CloudPhilosophy-TypesAndEstates#SaaS) and [PaaS](CloudPhilosophy-TypesAndEstates#PaaS) put more of these tasks into the cloud provider's hands, while [IaaS](CloudPhilosophy-TypesAndEstates#IaaS) puts most of them in the customer's, even the question of patching and upgrading OSes.

# Further Reading
For the details of how Azure implements these tasks, see [Identity, Access, Security](Azure-IAS) and [Azure Management and Governance](Azure-MgmtGov).