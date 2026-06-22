# Manageability
"Manageability" means management, deployment, and scaling of cloud resources, of which [compute](Azure-Implement-Compute) is typically the most expensive. It's distinct from security and governance, which is about managing configurations, security, and the like.

In the following text, "CM" means "Compute Module." The obvious sort of compute module is a VM, but there are also other types: App Service instances, Kubernetes pods, autonomous functions, Container Apps, and Logic Apps. Occasionally even certain sorts of database.

# Subtasks
## Autoscaling
Automatically adding more CMs when needed, and removing it when no longer needed. This is one of the core features of cloud systems.
## Deploying CMs
With preconfigured templates.

Azure uses ARM templates, Bicep, Terraform, and Azure Blueprints. These are all forms of Infrastructure as Code (IaC), which deploy various sorts of CMs.

Preconfigured templates are always going to be present if you're using horizontal scaling. No one's sitting there typing in configuration settings for each new CM as it's rolled out.

## Monitoring CM Health
[Azure Service Health](Azure-MgmtGov-Tools-ServiceHealth) can replace failing resources.

A CM can fail in various ways:
* The OS freezes
* The application crashes
* The CM's disk becomes corrupted
* Physical hardware issues affect the CM -- the hypervisor will detect these
* The CM ceases to respond to the cloud's oversight tools
* The CM becomes too slow, and can't be issued new processing resources to speed it up

In all of these cases, there are multiple possible actions:
* Remove the CM as a load-balancing destination until it catches up
* Restart it
* Delete it and spin up a new one
* Create new CM instances as load-balancing destinations

Azure's health-monitoring systems include [Azure Service Health](Azure-MgmtGov-Tools-ServiceHealth), [Load Balancer](Azure-Networking-Performance-LoadBalancer) (which sends out health probes), VM health tracking by [Azure VMWare Solution (AVS)](Azure-Implement-AVS), and the [Azure Monitor](Azure-MgmtGov-Tools-Monitor).

This can't help but feel a little dystopian, but remember that a CM isn't a person. Shutting off a failing CM is like abandoning a distracting train of thought, rather than firing a worker.

## Alerts
Warnings about CPU or memory utilization, growing or stuck queue lengths, request failures, possible security risks, or CM-resource health. Custom metrics can also be set up and reported on.

## Kinds of Management Tools
A visual-management UI, provided through a Web portal.
A CLI (command-line interface). (In Azure, this is also provided through a Web portal!)
REST APIs, if you care to write your own management software.
PowerShell scripting and automation, which is more or less implicit in providing a CLI.

# Who Handles Manageability?
There's generally a dedicated Operations Team responsible for these tasks, who'll often want to build scripts, batchfiles, and simple software using the CLI and API routes.