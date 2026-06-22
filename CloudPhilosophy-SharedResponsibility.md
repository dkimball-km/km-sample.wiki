# Overview
The Shared Responsibility Model is the particular way in which the cloud spares you some of the work on your data center.

In the Shared Responsibility Model, responsibilities are divided into the Control Plane (the parts provided and managed by the cloud provider) and the Data Plane (the parts provided and managed by the customer).

Under all cloud models except an on-premises private cloud, the physical datacenter and the network infrastructure are now the cloud provider's responsibility. This includes very physical concerns like cooling, cables, physical security, and onsite generators, as well as as well as network connectivity and the like.

By using a public cloud, you remove the physical side of the IT department from your company. This brings the strategic benefits of physical resilience, failover, and disaster hardening; the technical benefit of upgrades being the other people's responsibility; and the accounting benefits of opex instead of capex, and not having to own any assets. But the cloud isn't really about accounting; it's about allowing your bank to remain agnostic about the best brand of server coolant.

Under all cloud models, the cloud provider can't access your data -- by design, and down to the architectural level -- unless one of three things happen:
* You give their support staff temporary access
* You mis-configure your access settings
* They are served a search warrant by law enforcement (and if you encrypted your data yourself, that encrypted data is all they can turn over)

You own the information and data stored in your cloud estate, and you're responsible for determining which devices and accounts can interact with that data, on which terms. Azure provides [security and governance tools](CloudPhilosophy-Benefits-SecurityAndGovernance), to help you decide who should have access, and to make these decisions stick.

# Applications
## IaaS
In an IaaS system, the cloud provider provides the raw [compute](Azure-Implement-Compute) -- the VMs and their hypervisor, or other compute functionality -- along with the rest of the hardware: disk space, network bandwidth, data center cooling, physical security, and the like. You provide everything else, from the operating system on up.

Or, put another way, the cloud provider furnishes everything below the OS, and you furnish everything above it.

IaaS is a good model for a company that already has, and continues to write, its own software, but is concerned about getting a few more nines of uptime.

But it has flaws; in particular, the customer is responsible for updating and patching his operating system. Many IT departments would consider that a pure upside, since they want to validate patches and changes before they go into use, but this is a hazardous habit of mind. There are companies that remained on Windows XP or 7 even past its end of life, past the point where Microsoft stopped providing security updates, because they were still validating past updates and weren't ready to start validating a new OS.

In IaaS, you configure all [network controls](Azure-IAS-NetworkControls).

## PaaS
In PaaS, the cloud provider provides an operating system, and keeps it patched and up to date. They also provide middleware, often a great deal of it; many PaaS systems come with compilers, IDEs, and other useful middleware pre-installed.

In different PaaS systems, responsibilities for [network controls](Azure-IAS-NetworkControls), application development and maintenance, and identity and access management, will lie with the cloud provider or with the customer, or with a mix of both.

But generally speaking, in a PaaS system, you manage the application, data, and identity management, and the cloud provider manages everything else. Your data plane is smaller than it is in IaaS, and is focused on your differentiator.

The original cloud model was IaaS versus SaaS. PaaS is a back-formation, an ad-hoc name for a new category of cloud systems that evolved once clouds started to be used in real life: too customizable to be called SaaS, but too structured, too "opinionated" as they say in programming-language design, to really be called IaaS.

In PaaS, you configure firewalls, but the cloud provider normally handles most [network controls](Azure-IAS-NetworkControls). 

## SaaS
SaaS means that the cloud provider provides and develops the application, and the customer creates an account, controls who can log into it, and furnishes it with data. Here virtually all responsibilities -- everything except identity management and data entry -- are unloaded to the cloud provider, but the client gives up most flexibility.

Salesforce largely created the SaaS business model, and with good reason. Customer relations management (CRM) is something that every medium-to-large organization needs, but it isn't a core specialty or differentiator for any of them; so none of these organizations had any particular need to create their own CRM software, if a turn-key solution was available. They benefit from hiring Salesforce to run their CRM, just as they benefit from hiring Sysco to run their cafeterias.

In SaaS, the provider is fully responsible for [network controls](Azure-IAS-NetworkControls), and even for the application software. Your data plane is very small: just identity management (including access policies) and the data itself.