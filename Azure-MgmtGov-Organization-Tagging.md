# Tagging and Tagging Enforcement
A tag is a key-value pair of plaintext metadata, attached to a [resource, resource group, or subscription](Azure-LogicalOrganization) in your cloud estate. You might assign tags like "Environment = Production", "Owner = FinanceTeam", "CostCenter = 1234", "ContentSensitivity = PHI", and so on.

## What are Tags For?
### What do Tags Mean?
Tags provide information that your [subscriptions and resource groups](Azure-LogicalOrganization) are too coarse-grained to convey.

For example, a database might be tagged with "ContentSensitivity = PHI". A compute resource might be tagged with "CostCenter = Marketing". Any resource might be tagged with "RoleInSiemensSLA = Critical".

Microsoft hints that Environment, Owner, CostCenter, and Workload make good tags. Many companies mandate Owner, along with CostCenter, Project, and Environment.

### What do Tags Enable?
The [Cost Management tool](Azure-MgmtGov-CostManagement-CostMgmtTool) is already tightly integrated with tags, and supports using them for detailed billing reports. It can easily show you which departments and cost centers are spending your money on compute -- as well as storage, network bandwidth, and other resources -- and what roles they're spending it to fulfill. If you're spending a lot of resources on a mission-critical tag, that's at least unsurprising; if you're spending them on low-priority logging, you probably have a chance to save some money.

But tags aren't limited to Cost Management. Anything that can use the Azure API -- any microservice you write, and any turn-key Microsoft service -- can read tags and make decisions based on them.

DevOps is likely to make heavy use of tags, using [Logic Apps](Azure-Integration-LogicApps) and [Functions](Azure-Implement-Native-Functions) to shut down non-production VMs at night, create backups, enforce data retention, and apply monitoring rules.

Compliance is also likely to use them heavily, as with the "ContentSensitivity = PHI" tag above. Security will also find many uses for tags. In order to provide SLAs, you'll need to know which resources are involved in those SLAs. (If you write software to throttle parts of your estate in response to [budget issues](Azure-MgmtGov-CostManagement-CostMgmtTool#budgets), for example, you might exempt anything SLA-related from that throttling.)

Governance, resource management, and other cross-cutting concerns will benefit from tags as well.

So you can think of tags as a control surface for automation. Create the right tag, write the right code, and you can get the right behaviors.

## What Are Tags?
Tags are metadata that can be attached to any Azure resource. They're freeform, plaintext key-value pairs, limited to 512 characters per tag key (tag name) and 256 per tag value. Many organizations avoid spaces in tag keys (tag names), for simpler string handling in code.

Be warned, tag names are not case-sensitive, but tag values are. Both sides of this are common gotchas in production.

## How are They Enforced?
[Azure Policy](Azure-MgmtGov-Policy) allows you to specify tags, and to give them a set of allowed values. This way, you can have "Impact" values of "MissionCritical", "HighImpact", or "LowImpact" -- but not "None", "N/A", "Minimal", "MissionCrtical", or "LowImpcat".

Once a tag is defined, Azure Policy can require it to be present on every resource of a given type, or every resource in a given [subscription](Azure-LogicalOrganization#Subscriptions). (Remember that the _tag_ is required, but any particular _value_ is not. Maybe every resource in the subscription has to be tagged with "ContentSensitivity," but some are tagged with "ContentSensitivity = None".)

Azure Policy can likewise forbid creating certain resources unless suitable tag information is applied. It can apply tags automatically, when their values can be derived. (In particular, it can make objects inherit tags from parent objects.) And it can provide auditing reports of missing or incorrect tags. (A few older services and resources can't be tagged; Azure Policy is aware of this, and will not complain when they don't have tags.)

And you can go well beyond even these rules, but the details are outside the scope of the AZ-900.

You can also create, read, update, and delete tags through [Azure Portal](Azure-MgmtGov-Tools-Portal), [ARM templates](Azure-MgmtGov-ResourceManager), and the various less-interactive [administrative tools](Azure-MgmtGov-Tools-AdminTools).

[Azure Arc](Azure-MgmtGov-Tools-Arc) includes extensive functionality to enforce tags, even in [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) and [multi-cloud](CloudPhilosophy-TypesAndEstates#multi-cloud) estates. It can inspect tags and keep them consistent across all environments.

Tags are limited to 50 per resource, which does occasionally come up.

### Inheriting Tags
If you want resources to inherit tags from their parent subscription or resource group, you need to tell Azure Policy to carry this out. Resources don't inherit tags by default.

## Tags and ARM Templates
When you create an ARM template, you assign tags to it; when ARM creates a resource, it copies the tags from the template, applying those to the resource.

This is a driver of two potential problems.

First: when you edit the tags in a template, the tags assigned to existing resources don't change, even if they were created with that template.

But second: when ARM re-deploys a resource, it overwrites the tags that are currently on the resource. If someone manually added an Owner tag through Azure Portal, and ARM re-deploys the resource, that tag will be gone.