# Azure Service Health
Azure Service Health is the product where Microsoft's lucid naming convention breaks down.

Azure Service Health (the service) contains three sub-components: Azure Status, Service Health (without "Azure" at the front), and Resource Health. Service Health (the sub-component) can also generate service health alerts, sending them to the [Azure Portal](Azure-MgmtGov-Tools-Portal).

Azure Service Health (the service) also sends information out to [Azure Monitor](Azure-MgmtGov-Tools-Monitor), and reaches [Azure Portal](Azure-MgmtGov-Tools-Portal) from there. It can also be routed into [Log Analytics](Azure-MgmtGov-Tools-Monitor#log-analytics).

## Origins of the Name
Of this service, Azure Status -- which reports on the general status of the Azure cloud -- was the first element to be created. Resource Health was added a few months later, and Service Health shortly after that; then Microsoft wrapped the three under an umbrella service, Azure Service Health. It was hoped that the distinction between "Azure Service Health" and "Service Health" would be enough, but in practice this distinction is slight.

## Sub-Services
### Azure Status
A public dashboard that reports on the health of the Azure Cloud as a whole.

### Service Health (subservice)
A dashboard that conveys information at the [Subscription](Azure-LogicalOrganization#Subscription) level. What outages are affecting the [Region(s)](Azure-PhysicalImplementation#Regions) in which this Subscription operates? What planned maintenance is coming up? What security advisories are active?

Service Health can generate alerts, which appear in the [Azure Portal](Azure-MgmtGov-Tools-Portal).

### Resource Health
This monitors the health of your Azure resources, especially your compute resources.

For details, refer back to the discussion of [Manageability](CloudPhilosophy-Benefits-Manageability), specifically the discussion of [Monitoring Health of Compute Resources](CloudPhilosophy-Benefits-Manageability#monitoring-health-of-compute-instances).

## UI Elements
### Service Issues
A pane that shows a real-time appraisal of all issues that could be impacting your estate. It shows the issue name, the service of origin, a tracking ID, and other relevant information.

### Health Advisories
Warnings about issues that are coming soon, that you might need to respond to. When an Azure service is scheduled to be retired -- or when one of its APIs or features is scheduled to be retired -- it will be shown here. Configuration problems in your estate, and upgrades you need to perform, also appear here.

### Planned Maintenance
Warnings of when maintenance is occurring in the [physical side of Azure](Azure-PhysicalImplementation). You'll need to find ways to mitigate this, if it will affect your estate.

### Security Advisories
Warnings about ongoing security advisories. What platform vulnerabilities might affect your estate? What security incidents have happened in Azure recently? What privacy breaches have recently occurred?

These advisories involve sensitive information, and might require [elevated privilege](Azure-IAS-PrivilegedIdentityManagement) to view them.