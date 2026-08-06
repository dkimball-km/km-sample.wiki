This is my (David Kimball's) sample Knowledge Management portfolio: covering the Azure cloud, and derived from the notes that let me pass the AZ-900 without prior experience in Azure.

Still in development. Complete through [Networking Performance Tools](Azure-Networking-Performance) and the four core performance tools: [Load Balancer](Azure-Networking-Performance-LoadBalancer), [Application Gateway](Azure-Networking-Performance-ApplicationGateway), [Front Door](Azure-Networking-Performance-FrontDoor), and [Traffic Manager](Azure-Networking-Performance-TrafficManager). [API Management](Azure-Networking-Performance-APIManagement) is not yet done.

# [Cloud Philosophy](CloudPhilosophy)
* [Why and What is the Cloud?](CloudPhilosophy-Overview) 
    * [History of the Cloud](CloudPhilosophy-Overview-History)
* [Cloud Deployment Models, Service Models, and Estates](CloudPhilosophy-TypesAndEstates)
    * Deployment Models
        * Public
        * Private
        * Hybrid
        * Multicloud
    * Cloud Service Models
        * IaaS
        * PaaS
        * SaaS
* [Shared Responsibility Model](CloudPhilosophy-SharedResponsibility)
* [Consumption-Based Pricing Model](CloudPhilosophy-ConsumptionBasedPricing)
* [Benefits](CloudPhilosophy-Benefits)
    * [High Availability and Scalability](CloudPhilosophy-Benefits-HighAvailabilityAndScalability)
    * [Reliability and Predictability](CloudPhilosophy-Benefits-ReliabilityAndPredictability) (including the High Availability / Reliability distinction)
    * [Security and Governance](CloudPhilosophy-Benefits-SecurityAndGovernance)
    * [Manageability](CloudPhilosophy-Benefits-Manageability) (including Governance-Manageability distinction)

# [The Azure Cloud](Azure)
* [How to Implement an Application?](Azure-Implement)
    * [Recommended Architectures](Azure-Implement-Architectures)
        * [Stateless Coding](Azure-Implement-Architectures-Stateless)
        * [Parallelism and Concurrency](Azure-Implement-Architectures-ParallelismConcurrency)
        * [Microservices](Azure-Implement-Architectures-Microservices)
            * How large is a microservice? 4-10 developers.
    * [Definition of "Compute"](Azure-Implement-Compute)
    * [Lift-and-Shift](Azure-Implement-LiftShift)
        * [Azure Migrate](Azure-Implement-LiftShift-Migrate)
        * [VMs](Azure-Implement-VMs)
            * Not an emulator; managed access to hardware
            * Definition of hypervisor
        * [Azure VM deployment options](Azure-Implement-VMs-Deployment)
            * Single VMs
            * VM Scale Sets (VMSS)
            * VM Availability Sets
            * For Higher Resilience:
                * Zonal VMs
                * VMSS with Zonal Distribution
                * Zone-Redundant Services
                * Cross-Region Redundancy
        * [Azure VMWare Solution (AVS)](Azure-Implement-AVS)
            * VMWare stack on IaaS Azure
            * Use cases: rapid migration, datacenter exit, legacy workloads
            * Differences from Azure VMs
            * Integration with ExpressRoute, Arc, Azure networking
    * [Native Azure Compute](Azure-Implement-Native)
        * [Containers](Azure-Implement-Native-Containers)
            * What are Containers?
            * Azure Container Instances; use cases
            * Azure Container Apps; use cases
            * Kubernetes (AKS, Azure Kubernetes Services); use cases
        * [Functions](Azure-Implement-Native-Functions) (event-driven code)
        * Azure Logic Apps
        * Azure App Services
        * Azure Batch
    * [Azure Virtual Desktop](Azure-Implement-VirtualDesktop)
* [Storage Options](Azure-Storage)
    * [Storage service types](Azure-StorageTypes)
        * [Blobs](Azure-StorageTypes-Blobs)
            * Types of Blob
            * Data Lakes
            * Storage account types
        * [Disks](Azure-StorageTypes-Disks)
            * Not an emulator, as with VMs
            * Tiers of disk storage: standard HDD, standard SSD, premium SSD, premium SSD v2, Ultra Disk
        * [Files](Azure-StorageTypes-Files)
            * Moving Files
        * [Queues and Queue Storage](Azure-StorageTypes-Queues)
            * Lighter-weight and more performant than [Service Bus](Azure-Integration-ServiceBus) queues
            * Not suitable for retention, barring extra effort
            * Not fully FIFO
        * [Databases](Azure-StorageTypes-Databases)
            * [Azure Table Storage (ATS)](Azure-StorageTypes-Databases-ATS)
            * [SQL](Azure-StorageTypes-Databases-SQL)
                * Azure SQL
                * Other SQL Options
            * [CosmosDB](Azure-StorageTypes-Databases-CosmosDB)
    * [Archival Redundancy Tiers](Azure-Storage-RedundancyTiers)
        * Tier types, names, use cases
        * Role in providing High Availability and Reliability
    * [Migration](Azure-Storage-Migration)
        * Direct Transfer
        * Data Box
    * [Storage Account Endpoints](Azure-Storage-Endpoints)
* [Networking](Azure-Networking)
    * [VNets (Virtual Networks)](Azure-Networking-VNets)
    * [Endpoints](Azure-Networking-Endpoints)
        * Public
        * Restricted
        * Service
        * Private
    * [Isolation and Segmentation](Azure-Networking-IsolationAndSegmentation)
    * [Subnets](Azure-Networking-Subnets)
    * [Connectivity](Azure-Networking-Connectivity)
        * Internet Connectivity
        * On-Prem Connectivity
        * VNet-VNet Connectivity
        * Intra-Azure Connectivity
        * Specific technologies:
            * [ExpressRoute](Azure-Networking-Connectivity-ExpressRoute)
            * [Azure VPNs](Azure-Networking-Connectivity-VPNs)
    * [Routing Network Traffic](Azure-Networking-Routing)
    * [Filtering Network Traffic](Azure-Networking-Filtering)
        * Network Security Groups
        * Network Virtual Appliances
        * Azure Firewall
    * [Networking Performance Tools](Azure-Networking-Performance)
        * [Load Balancer](Azure-Networking-Performance-LoadBalancer) (Layer 4)
            * Load Balancer and VMs
        * [Application Gateway](Azure-Networking-Performance-ApplicationGateway) (CGI Gateway-like; routes to a part of your cloud estate depending on URL received)
        * [Front Door](Azure-Networking-Performance-FrontDoor) (Global Routing * CDN)
        * [Traffic Manager](Azure-Networking-Performance-TrafficManager) (DNS-based routing to most performant Region)
        * [API Management](Azure-Networking-Performance-APIManagement) (API gateway, throttling, auth, versioning) (Also part of Identity, Access, Security)
    * [DNS resolution](Azure-Networking-DNSResolution)
* [Integration](Azure-Integration)
    * Primary toolkit:
        * [Service Bus](Azure-Integration-ServiceBus)
            * Heavyweight compared to [Storage Queues](Azure-StorageTypes-Queues)
            * Feature-rich
            * Good for retention
            * FIFO guarantee
        * [Event Grid](Azure-Integration-EventGrid)
        * [Event Hub](Azure-Integration-EventHub)
        * [Logic Apps](Azure-Integration-LogicApps)
        * [Webhooks](Azure-Integration-Webhooks)
        * [API Management](Azure-Networking-Performance-APIManagement)
    * Closely related services:
        * [Functions](Azure-Implement-Native-Functions)
        * [Files](Azure-StorageTypes-Files)
* [Identity, Access, Security](Azure-IAS)
    * [Network Controls](Azure-IAS-NetworkControls)
    * [Encryption and Key Management](Azure-IAS-Encrypt)
        * Philosophy and Overview
        * [At Rest](Azure-IAS-Encrypt-AtRest)
            * SSE service
            * MMK
            * CMK
            * CPK
        * [In Transit](Azure-IAS-Encrypt-InTransit)
            * Automatic use of TLS/SSL
        * [In Use](Azure-IAS-Encrypt-InUse)
            * Tools Azure provides to implement it
        * [Azure Key Vault](Azure-IAS-Encrypt-KeyVault)
    * [Identity Management](Azure-IAS-Identity)
        * [EntraID](Azure-IAS-Identity-EntraID)
        * [ActiveDirectory](Azure-IAS-Identity-AD)
        * [Entra Domain Services](Azure-IAS-Identity-EntraDomainServices)
        * [External Identities for EntraID](Azure-IAS-Identity-EntraExternalIDs); Examples
    * [Securing Identity](Azure-IAS-SecuringIDs)
        * [Authentication Methods](Azure-IAS-SecuringIDs-AuthMethods)
            * SSO
            * MFA
            * Passwordless
            * OAuth
            * Token-based Auth
            * SAS
            * AD for Storage
        * [Azure Conditional Access](Azure-IAS-ConditionalAccess) (Also part of Intra-Network Security)
            * Modes
            * Use cases
    * [Intra-Network Security](Azure-IAS-IntraNetworkSecurity)
        * [Zero Trust Philosophy](Azure-IAS-IntraNetworkSecurity-ZeroTrust)
            * Verify Explicitly
            * Least-Privileged Access: JIT, JEA
            * Assume Breach
            * Fortress architecture analogy; secure areas within the network
        * [Defense in Depth Philosophy](Azure-IAS-IntraNetworkSecurity-DefenseInDepth)
            * Physical
            * Identity and Access
            * Perimeter
            * Network
            * Compute
            * Application
            * Data
        * [Conditional Access](Azure-IAS-ConditionalAccess)
        * [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC) (Also part of Management and Governance)
            * [Resource Manager](Azure-MgmtGov-ResourceManager) (Also part of Management and Governance)
                * [Resource Locks](Azure-MgmtGov-ResourceManager-ResourceLocks)
                    * CanNotDelete
                    * ReadOnly
                    * See also [Azure Policy](Azure-MgmtGov-Policy)
            * [Control Plane and Data Plane](Azure-IAS-RBAC-ControlAndDataPlanes)
            * Applies to scope; inherited by lower scopes
            * [Management of RBAC permissions](Azure-IAS-RBAC-ManagingRBAC) (Owner, Contributor, Reader)
        * [Network Segmentation](Azure-IAS-NetworkSegmentation)
        * [Identity Protection](Azure-IAS-IdentityProtection)
        * [Privileged Identity Management](Azure-IAS-PrivilegedIdentityManagement)
        * [Continuous Access Evaluation](Azure-IAS-ContinuousAccessEvaluation)
    * [API Management](Azure-Networking-Performance-APIManagement)
    * [Microsoft Defender for Cloud](Azure-IAS-Defender)
        * Extensibility
            * Agentless access and analysis
        * Cloud Security Posture Management (CSPM); Assess, Secure
        * Cloud Workload Protection Platform (CWPP); Secure, Defend
        * Threat detection and response; active measures; Defend
    * [Microsoft Sentinel (SEIM/SOAR)](Azure-IAS-Sentinel) (TODO)
* [Azure Management and Governance](Azure-MgmtGov)
    * Design philosophy
        * Cross-cutting access and organization; ToySiemens example where Compliance needs access to German Missiles and American Healthcare but not Industrial Machinery
    * [Management Tools](Azure-MgmtGov-Tools)
        * [Azure Portal](Azure-MgmtGov-Tools-Portal)
            * [Resource Navigation](Azure-MgmtGov-Tools-Portal-Navigation)
            * [Resource Blades](Azure-MgmtGov-Tools-Portal-ResourceBlades)
            * [Activity Logs](Azure-MgmtGov-Tools-Portal-ActivityLogs)
        * [Azure Monitor](Azure-MgmtGov-Tools-Monitor)
            * Metrics
            * Logs
            * Alerts
            * [Application Insights](Azure-MgmtGov-Tools-Monitor-ApplicationInsights)
            * [Log Analytics](Azure-MgmtGov-Tools-Monitor-LogAnalytics)
            * [Azure Autoscale](Azure-Implement-Autoscale)
        * [Azure Advisor](Azure-MgmtGov-Tools-Advisor)
            * [Cost Recommendations](Azure-MgmtGov-Tools-Advisor-Cost)
            * [Security Recommendations](Azure-MgmtGov-Tools-Advisor-Security)
            * [Reliability Recommendations](Azure-MgmtGov-Tools-Advisor-Reliability)
            * [Operational Excellence](Azure-MgmtGov-Tools-Advisor-Operational)
        * [Service Health](Azure-MgmtGov-Tools-ServiceHealth)
            * What is a Healthy or Unhealthy Service?
            * [Service Issues](Azure-MgmtGov-Tools-ServiceHealth-Issues)
            * [Health Advisories](Azure-MgmtGov-Tools-ServiceHealth-Advisories)
            * [Planned Maintenance](Azure-MgmtGov-Tools-ServiceHealth-Maintenance)
        * [Azure Arc](Azure-MgmtGov-Tools-Arc)
            * Private cloud (on-prem), multicloud, edge
            * Arc-enabled servers, Kubernetes, SQL
            * Extending policy, RBAC, tagging, and monitoring across hybrid/multicloud estates
        * [Azure Resource Manager (ARM)](Azure-MgmtGov-Tools-ResourceManager)
        * [Administrative Tools](Azure-MgmtGov-Tools-AdminTools)
            * Azure Cloud Shell
            * Azure CLI
            * Azure PowerShell
    * [Resource Manager](Azure-MgmtGov-ResourceManager) (Also part of Intra-Network Security)
        * [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC) (Also part of Intra-Network Security)
    * [Details of budgeting compute](Azure-MgmtGov-BudgetingCompute)
    * [Details of budgeting storage](Azure-MgmtGov-BudgetingCompute)
    * [Structural Organization](Azure-MgmtGov-Organization)
        * Hierarchy from Management Group down to Resource
        * Examples of Resources
        * [Tagging and Tagging Enforcement](Azure-MgmtGov-Organization-Tagging)
    * [Cost Management](Azure-MgmtGov-CostManagement)
        * Philosophy; not nickel-and-diming
        * [Pricing Calculator](Azure-MgmtGov-CostManagement-PricingCalculator) for pre-deployment
        * Cost Management once deployed
            * [Cost Analysis](Azure-MgmtGov-CostManagement-Analysis)
                * Budget alerts
                * Credit alerts
                * Department Spending Quota alerts
            * [Budgets](Azure-MgmtGov-CostManagement-Budgets)
        * [Reservations](Azure-MgmtGov-CostManagement-Reservations)
        * [Savings Plan](Azure-MgmtGov-CostManagement-SavingsPlan)
        * [Spot Pricing](Azure-MgmtGov-CostManagement-SpotPricing)
    * [Azure Policy](Azure-MgmtGov-Policy)
        * Policy definitions
        * [Initiatives](Azure-MgmtGov-Policy-Initiatives)
        * [Compliance view](Azure-MgmtGov-Policy-Compliance)
        * [Deny](Azure-MgmtGov-Policy-Deny)
        * [DeployIfNotExists](Azure-MgmtGov-Policy-DeployIfNotExists)
        * See also [Resource Locks](Azure-MgmtGov-ResourceManager-ResourceLocks) in [Resource Manager](Azure-MgmtGov-ResourceManager)
* [AI/ML](Azure-AIML)
    * [Azure AI Services](Azure-AIML-AIServices): Vision, Speech, Language, Search
    * [Azure Machine Learning](Azure-AIML-ML): workspaces, pipelines, compute clusters
    * [Azure Databricks](Azure-AIML-Databricks): collaborative analytics
    * [Azure Synapse Analytics](Azure-AIML-SynapseAnalytics): big data, warehousing
* [IoT](Azure-IoT)
    * [Azure IoT Hub](Azure-IoT-Hub)
    * [Azure IoT Edge](Azure-IoT-Edge)
* [Logical Organization of Azure](Azure-LogicalOrganization)
* [Physical Implementation of Azure](Azure-PhysicalImplementation)
    * Availability Zones
    * Regions
    * Geopolitical Regions
    * Network Backbone

TODO: Cross-cutting tagging system. Tags needed: Compute, Storage, Networking, Identity, Security, Governance, Cost, Monitoring, Architecture, Migration
