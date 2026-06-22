# Security
The art of protecting systems from outside threats.

# Governance
The art of managing and controlling systems, enforcing internal standards.

# Why are these two together?
"Security and governance" is a standard term in cloud architectures. "Security" means protecting systems; "Governance" means controlling them.

Security and governance have only to much to do with each other, conceptually speaking; but they live under the same umbrella for good reason: these are administrative tasks, unrelated to your business logic. Every organization has to do these tasks, but no organization can use them as its differentiators; and so, no one has a reason to reinvent these particular wheels.

Also, poor governance creates security risks. Imagine a database contains personally-identifying health information, which could be called both PII and PHI. It's [tagged](Azure-MgmtGov-Organization-Tagging) PII and is unencrypted. If the software only has a rule that databases tagged PHI must be encrypted, this database will remain unencrypted, and so will remain vulnerable to an attacker.

# [Distribution of Responsibilities](CloudPhilosophy-SharedResponsibility)
SaaS and PaaS put more of these tasks into the cloud provider's hands, while IaaS puts most of them in the customer's, even the question of patching and upgrading OSes.

# Further Reading
For the details of these two tasks, see [Identity, Access, Security](Azure-IAS) and [Azure Management and Governance](Azure-MgmtGov).