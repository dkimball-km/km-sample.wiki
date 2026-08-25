# Azure Portal
The Azure Portal is Azure's main landing page and control panel. If you've worked with Azure commercially, or if you've done the Microsoft Learn exercise [to create a static website in Azure](https://learn.microsoft.com/en-us/training/modules/host-a-web-app-with-azure-app-service/), you'll instantly recognize it.

Azure Portal is one way of understanding and reconfiguring your cloud estate, but there are other ways to get the same data and make the same changes. In particular, Azure offers a variety of [command-line tools and SDKs](Azure-MgmtGov-Tools-AdminTools).

Azure Portal includes three main sub-modules of note: Resource Navigation, Resource Blades (or Resource Panes), and Activity Logs.

## Resource Navigation
Resource Navigation is the left pane always visible in the Azure Portal. It allows you to browse, search, and filter all [resources](Azure-LogicalOrganization#Resources) in the Azure part of your cloud estate; with [Azure Arc](Azure-MgmtGov-Tools-Arc), it can also show [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) and [multicloud](CloudPhilosophy-TypesAndEstates#multi-cloud) assets.

From Resource Navigation, you can create and remove assets, and reconfigure them. The [static website tutorial](https://learn.microsoft.com/en-us/training/modules/host-a-web-app-with-azure-app-service/) uses Resource Navigation exclusively.

## Resource Blades or Panes
These are the detail panes that open when you click on a resource in the Azure Portal, and that you can close at any time. The Resource Navigation pane, always visible on the left side of the screen, is a pane but not a blade; unlike blades, it can't be closed.

When you view a resource from Resource Navigation, you get a blade: a closeable pane that opens to the right. Each time you open another resource from this resource, you get another blade, a little bit further to the right than the previous one. The visual navigation tree is horizontal, rather than vertical.

This arrangement makes good use of horizontal screen space, and is better suited to a modern 16:9 monitor than a traditional vertical hierarchy would be.

Be advised, blades don't make any changes to your cloud estate until you submit an action.

### The Name "Blade"
"Blade" is the term that Azure originally used for its distinctive style of pane, which slide into the screen from left to right. But the term for such panes elsewhere in the UI-UX world is just "pane."

As of mid-2026, Microsoft is seeking to stop using the term "blade" and move to the industry-standard term "pane;" the Microsoft style guide [forbids using the word "blade" entirely](https://learn.microsoft.com/en-us/style-guide/a-z-word-list-term-collections/b/blade). But "blade" remains the standard term in Azure's internals and its SDK, and in older Microsoft Learn materials.

So it's important to know both terms, "blade" and "pane," and to know that blades are one of the kinds of panes provided in Azure.

## Activity Logs
Activity Logs record all [control-plane](Azure-MgmtGov-ControlAndDataPlanes#control-plane) changes made to your cloud estate. This includes changes made in the Azure Portal, but also changes made through [command-line tools](Azure-MgmtGov-Tools-AdminTools), [ARM (Resource Manager) templates](Azure-MgmtGov-ResourceManager#templates-bicep-json), and [SDKs](Azure-MgmtGov-Tools-AdminTools#SDKs).

These logs are maintained by [Azure Monitor](Azure-MgmtGov-Tools-Monitor#Logs), and can be viewed there.