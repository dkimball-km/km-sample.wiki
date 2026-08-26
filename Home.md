This is my (David Kimball's) sample portfolio for technical writing and knowledge management. It describes the Azure cloud at the level of the AZ-900, and is based on the notes that let me pass the AZ-900 through independent self-study, without prior experience in Azure.

Still in development. [Azure Management and Governance](Azure-MgmtGov) is not yet written, but the following articles beneath it are complete:
* [Control Plane and Data Plane](Azure-MgmtGov-ControlAndDataPlanes)
* [Management and Governance Tools](Azure-MgmtGov-Tools)
    * [Azure Portal](Azure-MgmtGov-Tools-Portal)
    * [Azure Monitor](Azure-MgmtGov-Tools-Monitor)
    * [Azure Advisor](Azure-MgmtGov-Tools-Advisor)
    * [Service Health](Azure-MgmtGov-Tools-ServiceHealth)
    * [Azure Arc](Azure-MgmtGov-Tools-Arc)
    * [Azure Resource Manager (ARM)](Azure-MgmtGov-ResourceManager) (Also part of Intra-Network Security)
    * [Administrative Tools](Azure-MgmtGov-Tools-AdminTools)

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
    * [Azure DNS](Azure-Networking-DNS)
* [Integration](Azure-Integration)
    * Concepts:
        * [Pub-Sub Pattern](Azure-Integration-PubSub)
        * [Push and Pull Messaging](Azure-Integration-PushPull)
    * Primary toolkit:
        * [Service Bus](Azure-Integration-ServiceBus)
            * Heavyweight compared to [Storage Queues](Azure-StorageTypes-Queues)
            * Feature-rich
            * Good for retention
            * Closer to a FIFO guarantee
        * [Event Grid](Azure-Integration-EventGrid)
        * [Event Hub](Azure-Integration-EventHub)
        * [Logic Apps](Azure-Integration-LogicApps)
        * [Webhooks](Azure-Integration-Webhooks)
    * Defending Integration:
        * [API Management](Azure-Networking-Performance-APIManagement)
    * Closely Related Services:
        * [Functions](Azure-Implement-Native-Functions)
        * [Files](Azure-StorageTypes-Files)
* [Identity, Access, Security](Azure-IAS)
    * [Network Controls](Azure-IAS-NetworkControls)
    * [Encryption](Azure-IAS-Encrypt)
        * Philosophy
        * Keys
        * At Rest
        * In Transit
            * Tradeoffs
        * In Use
        * [Key Management](Azure-IAS-Encrypt-KeyManagement)
            * MMK
            * CMK
            * CPK
            * Azure Key Vault
    * [Identity Management](Azure-IAS-Identity)
        * An Identity isn't a Person
        * [Identity Management Tools](Azure-IAS-IdentityTools)
            * [Entra ID](Azure-IAS-IdentityTools-EntraID)
                * Managed Identities
                * [Device Management](Azure-IAS-IdentityTools-EntraID-DeviceManagement)
            * [ActiveDirectory](Azure-IAS-IdentityTools-AD)
            * [Entra Domain Services](Azure-IAS-IdentityTools-EntraDomainServices)
            * [External Identities for EntraID](Azure-IAS-IdentityTools-EntraExternalIDs); Examples
        * [Securing Identity](Azure-IAS-SecuringIDs)
            * [Authentication Methods](Azure-IAS-SecuringIDs-AuthMethods)
                * Passwords
                * MFA
                * Passwordless
            * [Azure Conditional Access](Azure-IAS-ConditionalAccess) (Also part of Intra-Network Security)
                * Modes
                * Use cases
        * [Single Sign-On (SSO)](Azure-IAS-Identity-SSO)
        * [OAuth](Azure-IAS-Identity-OAuth)
    * [Intra-Network Security](Azure-IAS-IntraNetworkSecurity)
        * [Zero Trust Philosophy](Azure-IAS-IntraNetworkSecurity-ZeroTrust)
            * Verify Explicitly
            * Least-Privileged Access: JIT, JEA
            * Assume Breach
            * Castle analogy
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
            * [Azure Resource Manager (ARM)](Azure-MgmtGov-ResourceManager) (Also part of Management and Governance)
                * Resource Locks
                    * CanNotDelete
                    * ReadOnly
                    * See also [Azure Policy](Azure-MgmtGov-Policy)
            * Applies to scope; inherited by lower scopes
            * Management of RBAC permissions (Owner, Contributor, Reader)
        * [Network Segmentation](Azure-Networking-IsolationAndSegmentation)
        * [Entra ID Protection](Azure-IAS-EntraIDProtection)
        * [Privileged Identity Management (PIM)](Azure-IAS-PrivilegedIdentityManagement)
        * [Continuous Access Evaluation (CAE)](Azure-IAS-ContinuousAccessEvaluation)
    * [Microsoft Defender for Cloud](Azure-IAS-Defender)
        * Extensibility
            * Agentless access and analysis
        * Cloud Security Posture Management (CSPM); Assess, Secure
        * Cloud Workload Protection Platform (CWPP); Secure, Defend
        * Threat detection and response; active measures; Defend
* [Azure Management and Governance](Azure-MgmtGov)
    * Design philosophy
    * [Control Plane and Data Plane](Azure-MgmtGov-ControlAndDataPlanes)
    * [Management and Governance Tools](Azure-MgmtGov-Tools)
        * Interfaces:
            * [Azure Portal](Azure-MgmtGov-Tools-Portal)
                * Resource Navigation
                * Resource Blades or Panes
                * Activity Logs
            * [Administrative Tools](Azure-MgmtGov-Tools-AdminTools)
                * Azure Cloud Shell
                * Azure CLI
                * Azure PowerShell
                * SDKs
            * [Azure Mobile App](Azure-MgmtGov-Tools-MobileApp)
        * Guidance:
            * [Azure Advisor](Azure-MgmtGov-Tools-Advisor)
                * Cost Recommendations
                * Security Recommendations
                * Reliability Recommendations
                * Operational Excellence
            * [Azure Service Health](Azure-MgmtGov-Tools-ServiceHealth)
                * Azure Status
                * Service Health
                * Resource Health
                * UI Elements
        * Engines:
            * [Azure Monitor](Azure-MgmtGov-Tools-Monitor)
                * Metrics
                * Logs
                * Alerts
                * Application Insights
                * Log Analytics
                * Azure Autoscale
            * [Azure Arc](Azure-MgmtGov-Tools-Arc)
            * [Azure Resource Manager (ARM)](Azure-MgmtGov-ResourceManager) (Also part of Intra-Network Security)
                * [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC) (Also part of Intra-Network Security)
    * [Details of budgeting compute](Azure-MgmtGov-BudgetingCompute)
    * [Details of budgeting storage](Azure-MgmtGov-BudgetingCompute)
    * [Structural Organization](Azure-MgmtGov-Organization) -- TODO, reconcile with [Logical Organization of Azure](Azure-LogicalOrganization) at the top level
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
        * Initiatives
        * Compliance view
        * Deny
        * DeployIfNotExists
        * See also [Resource Locks](Azure-MgmtGov-ResourceManager#Resource-Locks) in [Resource Manager](Azure-MgmtGov-ResourceManager)
* [AI/ML](Azure-AIML)
    * Azure AI Services: Vision, Speech, Language, Search
    * Azure Machine Learning: workspaces, pipelines, compute clusters
    * Azure Databricks: collaborative analytics
    * Azure Synapse Analytics: big data, warehousing
    * Integration with [Azure Monitor](Azure-MgmtGov-Tools-Monitor) and other internal use
* [IoT](Azure-IoT)
    * Azure IoT Hub
    * Azure IoT Edge
* [Logical Organization of Azure](Azure-LogicalOrganization) -- TODO, reconcile or merge with [Structural Organization](Azure-MgmtGov-Organization) in Management and Governance
* [Physical Implementation of Azure](Azure-PhysicalImplementation)
    * Availability Zones
    * Regions
    * Geopolitical Regions
    * Network Backbone

TODO: Cross-cutting tagging system. Tags needed: Compute, Storage, Networking, Identity, Security, Governance, Cost, Monitoring, Architecture, Migration
