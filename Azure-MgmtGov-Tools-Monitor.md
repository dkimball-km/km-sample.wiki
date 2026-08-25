# Azure Monitor
Azure Monitor is an observational telemetry service, which gathers data about what's going on in your cloud estate. (Including a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) or [multicloud](CloudPhilosophy-TypesAndEstates#multi-cloud), if [Azure Arc](Azure-MgmtGov-Tools-Arc) is installed.)

It doesn't have a UI of its own, but sends its information to [Azure Portal](Azure-MgmtGov-Tools-Portal) to be rendered and interacted with.

It also can't make any changes to your estate; it can only observe. For making [control plane](Azure-MgmtGov-ControlAndDataPlanes#control-plane) changes, use [Azure Portal](Azure-MgmtGov-Tools-Portal) or the command-line and SDK [administrative tools](Azure-MgmtGov-Tools-AdminTools).

## Metrics
Monitor will gather key metrics for each Azure resource deployed in your estate, and can be customized to track other information as well. The data gathered can be viewed in Metrics Explorer or exported.

These metrics are numeric values, marked with resource of origin and timestamp. Logs, discussed below, are event-based, and can contain more information.

## Alerts
Azure Monitor provides a number of standard alerts, based on poor [service health](Azure-MgmtGov-Tools-ServiceHealth) and other predefined metrics. You can also create custom alert rules, which can be stateful or stateless. When Azure Monitor generates an alert, it can produce a notification in [Azure Portal](Azure-MgmtGov-Tools-Portal); it can also send a Teams message or an e-mail, or take other actions or generate other communications.

## Log Analytics
Log Analytics collects and collates logs that other services, like [Entra ID](Azure-IAS-IdentityTools-EntraID), generate. It passes on its findings to the main Azure Monitor, and to [Azure Portal](Azure-MgmtGov-Tools-Portal).

Within Log Analytics, you can query logs with the Azure-specific Kusto Query Language (KQL), or export logs for analysis elsewhere. KQL is especially well suited to working with the large amounts of data that [Event Grid](Azure-Integration-EventGrid) and [Event Hub](Azure-Integration-EventHub) generate.

### Logs and Metrics
Logs are larger and longer than metrics. A metric is just a number (with a record of where it comes from, what it represents, and when it was recorded); a log might contain text or structured data.

### Activity Logs
As mentioned [in the Azure Portal article](Azure-MgmtGov-Tools-Portal#activity-logs), Azure Monitor collates and maintains the Activity Logs that Azure Portal displays. These record all [control-plane](Azure-MgmtGov-ControlAndDataPlanes#control-plane) changes made to your estate, whether by [Azure Portal](Azure-MgmtGov-Tools-Portal), by [ARM](Azure-MgmtGov-ResourceManager#templates-bicep-json), or by [command-line tools and SDKs](Azure-MgmtGov-Tools-AdminTools).

## Application Insights
A telemetry tool that monitors, and reports on, how the different parts of your cloud estate are behaving. It's highly customizable, and uses industry-standard OTel (OpenTelemetry) SDKs. Azure Monitor supports a variety of visualizations for this data.

## Azure Autoscale
Autoscale can automatically add and remove [VMs](Azure-Implement-VMs) in [VM Scale Sets](Azure-Implement-VMs-Deployment#vm-scale-sets), or containers in [Container Apps](Azure-Implement-Native-Containers#azure-container-apps-aca) or [Kubernetes](Azure-Implement-Native-Containers#azure-kubernetes-services-aks).

It can even do this proactively. Autoscale can observe your estate with a specialized [AI/ML](Azure-AIML) tool called Predictive Autoscale, learning when you tend to have rushes of users or customers. It can then scale up your compute just before a rush of activity is likely to appear, so that your customers and users won't encounter as much latency.

## Diagnostic Settings
Azure Monitor can be configured to route its logs and metrics to Log Analytics, [Event Hub](Azure-Integration-EventHub), or [storage accounts](Azure-StorageTypes#azure-storage-accounts). This configuration is done in Diagnostic Settings.