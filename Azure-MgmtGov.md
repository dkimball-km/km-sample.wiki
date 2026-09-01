# Management and Governance
Azure management and governance is a straightforward subject, but a large part of the AZ-900. Pay attention here!

Management and Governance thinks in terms of a divide between the [control plane and data plane](Azure-MgmtGov-ControlAndDataPlanes).

Neither of these is a single page or service or program. But the control plane is where you set up and configure your cloud estate, and the data plane is where your organization's actual work is done.

[Compute](Azure-Implement) and [storage](Azure-Storage) are 100% data plane (once the resources are created and configured). Management and Governance is 100% control plane. [IAS](Azure-IAS), [Networking](Azure-Networking), and [Integration](Azure-Integration) are a mix of control and data plane behaviors, with IAS the most strongly control-plane, integration the most strongly data-plane.

## [Management and Governance Tools](Azure-MgmtGov-Tools)
Azure offers a wide variety of tools, some with UIs (whether command-line or visual), some running purely on the back end. [These tools](Azure-MgmtGov-Tools) are a large part of the AZ-900, and are worth taking the time to understand.

## [Cost Management](Azure-MgmtGov-CostManagement)
Azure also provides tools to help you achieve the most efficient deployment you can. This helps you to get as much as you can out of your cloud expenditure, helps to attract customers from the better-established Amazon and Google clouds, and helps Microsoft to make sensible decisions about how much hardware to buy for Azure.

## [Tagging and Tagging Enforcement](Azure-MgmtGov-Organization-Tagging)
One of Azure's underlying management and governance tools is tagging. By themselves, tags do nothing; but [Azure Policy](Azure-MgmtGov-Policy) looks to tags to tell it what to do, and other services ([including ones you write!](Azure-Implement-Architectures)) can do the same.

## [Azure Policy](Azure-MgmtGov-Policy)
A powerful rule-enforcement engine, closely associated with tagging but capable of doing almost anything. Azure Policy is complex and powerful enough that it can be a career in its own right, but you only need to know the basics for the AZ-900.