# Overview
The Shared Responsibility Model is the particular way in which the cloud spares you some of the work on your data center.

Under all cloud models except on-prem, the physical datacenter and the network infrastructure are now the cloud provider's responsibility. This includes very physical concerns like cooling, cables, physical security, and onsite generators, as well as as well as network connectivity and the like.

By using a public cloud, you remove the physical side of the IT department from your company. This brings the strategic benefits of physical resilience, failover, and disaster hardening; the technical benefit of upgrades being the other people's responsibility; and the accounting benefits of opex instead of capex, and not having to own any assets. But the cloud isn't really about accounting; it's about allowing your bank to remain agnostic about the best brand of server coolant.

Under all cloud models, the cloud provider shouldn't be able to see your data, and promises not to. (But a cloud as a whole can be hacked; or a cloud provider might be compelled by a search warrant to turn your data over; or your encryption and access might be weaker than they look, allowing your personal part of the network to be hacked.) You own the information and data stored in it, and you're responsible for determining which devices and accounts can interact with it on what terms.

# Applications
## IaaS
In an IaaS system, the cloud provider provides the raw "compute," the virtualized computer functionality, and you provide everything else, even the operating system. This is a good model for a company that already has, and continues to write, its own software, but is concerned about getting a few more nines of uptime.

But it has flaws; in particular, the customer is responsible for updating and patching his operating system. Many IT departments would consider that a pure upside, since they want to validate patches and changes before they go into use, but this is a hazardous habit of mind. There are companies that remained on Windows XP or 7 even past its end of life, past the arrival of new security updates at all, because they were still validating updates and weren't ready to start validating a new OS.

In IaaS, you configure all [network controls](Azure-IAS-NetworkControls).

## PaaS
In PaaS, the cloud provider provides an operating system, and keeps it patched and up to date. In different PaaS systems, responsibilities for network controls (see that section below), application development and maintenance, and identity and access management, will lie with the cloud provider or with the customer, or with a mix of both.

The original cloud model was IaaS versus SaaS. PaaS is a back-formation, an ad-hoc name for a new category of cloud systems that evolved once clouds started to be used in real life: too customizable to be called SaaS, but too structured, too "opinionated" as they say in programming-language design, to really be called IaaS.

In PaaS, you configure firewalls, but the cloud provider handles most [network controls](Azure-IAS-NetworkControls). 

## SaaS
SaaS means that the cloud provider provides and develops the application, and the customer creates an account, controls who can log into it, and furnishes it with data. Here virtually all responsibilities are unloaded to the cloud provider, but the client gives up most flexibility.

Salesforce largely created the SaaS business model, and with good reason. Customer relations management is something that every medium-to-large organization needs, that isn't a core specialty or differentiator for any of them, and that benefits from purpose-built software. Just about every large organization benefits from hiring Salesforce to do the job, just as they benefit from hiring Sysco.

In SaaS, the provider is fully responsible for [network controls](Azure-IAS-NetworkControls). You only configure access policies.