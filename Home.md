This is my (David Kimball's) sample Knowledge Management portfolio: covering the Azure cloud, and derived from my notes for the AZ-900.

Still in very early development as of 6/10/26.

Cloud Philosophy
* Why and What is the Cloud?
* Kinds of Cloud
* Cloud Estate definition
* Models
    * Shared Responsibility
    * Consumption-Based
* Benefits
    * High Availability and Scalability
    * Reliability and Predictability (including the High Availability / Reliability distinction)
    * Security and Governance
    * Manageability (including Governance-Manageability distinction)
* Service Types
    * IaaS; its uses
    * PaaS; its uses; its history as initially an ad-hoc solution
    * SaaS; its uses; some SaaS'es you've heard of; SaaS as not technically making something a hybrid cloud

The Azure Cloud
* How to Implement an Application?
    * Software Philosophy
        * Stateless Coding and Parallelism
        * Microservices (including how "micro" means "two-pizza team")
    * Definition of "Compute"
    * Lift-and-Shift
        * VMs
            * Not an emulator; managed access to hardware
    * Native Azure
        * Containers
            * What are Containers?
            * Azure Container Instances; use cases
            * Azure Container Apps; use cases
            * Kubernetes (AKS, Azure Kubernetes Services); use cases
        * Functions (event-driven code; see also Azure Logic Apps)
        * Azure Logic Apps (workflow orchestration; see also Azure Functions)
        * Azure App Services
        * Azure Batch
* What is Compute? (Options recap from discussion in How to Implement an Application; links to budgeting under Management and Governance)
* Storage Options
    * Storage service types
        * Blobs
            * Tiers and their Roles
            * Data Lakes
            * Archival Redundancy Tiers (LRS, ZRS, GRS, variations)
            * Storage account types
        * Disks
            * Not an emulator, as with VMs
            * Tiers of disk storage: HDD, SSD, high-performance SSD
        * Files
        * Queues
            * Azure Queue Storage
            * Azure Messaging Store
        * Databases
            * CosmosDB
            * Azure SQL
            * Azure Table Storage
    * Migration
        * Data Box
    * Accessing Storage
* Networking
    * VNets (Virtual Networks)
        * Public, Service, Private endpoints
        * Isolation and Segmentation
        * Connectivity
            * Internet Connectivity
            * On-Prem Connectivity
                * ExpressRoute
            * VNet-VNet Connectivity
            * Intra-Azure Connectivity
        * Routing Network Traffic
        * Filtering Network Traffic
            * Network Security Groups
            * Network Virtual Appliances
            * Azure Firewall
    * Networking Performance Tools
        * Load Balancer (Layer 4)
        * Application Gateway (CGI Gateway-like; routes to a part of your cloud estate depending on URL received)
        * Front Door (Global Routing * CDN)
        * Traffic Manager (DNS-based routing to most performant Region)
        * API Management (API gateway, throttling, auth, versioning)
    * DNS resolution
* Identity, Access, Security
    * Encryption and Key Management
        * Philosophy and Overview
        * At Rest
            * SSE service
            * MMK
            * CMK
            * CPK
        * In Transit
            * Automatic use of TLS/SSL
        * In Use
            * Tools Azure provides to implement it
        * Azure Key Vault
    * Identity Management
        * EntraID
        * ActiveDirectory
        * Entra Domain Services
        * External Identities for EntraID; Examples
    * Securing Identity
        * Authentication Methods
            * SSO
            * MFA
            * Passwordless
        * Azure Conditional Access
            * Modes
            * Use cases
    * Intra-Network Security
        * Zero Trust Philosophy
            * Verify Explicitly
            * Least-Privileged Access: JIT, JEA
            * Assume Breach
            * Fortress architecture analogy; secure areas within the network
        * Defense in Depth Philosophy
            * Physical
            * Identity and Access
            * Perimeter
            * Network
            * Compute
            * Application
            * Data
        * Cross-reference to Conditional Access
        * RBAC
            * Resource Manager
                * Resource Locks
                    * CanNotDelete
                    * ReadOnly
                    * See also Azure Policy
            * Control Plane and Data Plane
            * Applies to scope; inherited by lower scopes
            * Management of RBAC permissions themselves (Owner, Contributor, Reader)
        * Network Segmentation
        * Identity Protection
        * Privileged Identity Management
        * Continuous Access Evaluation
    * Cross-reference: Azure API Management
    * Microsoft Defender for Cloud
        * Extensibility
            * Agentless access and analysis
        * Cloud Security Posture Management (CSPM); Assess, Secure
        * Cloud Workload Protection Platform (CWPP); Secure, Defend
        * Threat detection and response; active measures; Defend
    * Microsoft Sentinel (SEIM/SOAR; TODO)
* Management and Governance
    * Design philosophy
        * Cross-cutting access and organization; ToySiemens example where Compliance needs access to German Missiles and American Healthcare but not Industrial Machinery
    * Management Tools
        * Azure Portal
            * Resource Navigation
            * Resource Blades
            * Activity Logs
        * Azure Monitor
            * Metrics
            * Logs
            * Alerts
            * Application Insights
            * Log Analytics
        * Azure Advisor
            * Cost Recommendations
            * Security Recommendations
            * Reliability Recommendations
            * Operational Excellence
        * Service Health
            * What is a Healthy or Unhealthy Service?
            * Service Issues
            * Health Advisories
            * Planned Maintenance
    * Resource Manager
        * RBAC
    * Details of budgeting compute
    * Details of budgeting storage
    * Structural Organization
        * Hierarchy from Management Group down to Resource
        * Examples of Resources
        * Tagging and Tagging Enforcement
    * Cost Management
        * Philosophy; not nickel-and-diming
        * Pricing Calculator for pre-deployment
        * Cost Management once deployed
            * Cost Analysis
                * Budget, Credit, Department Spending Quota alerts
            * Budgets
        * Reservations
        * Savings Plan
        * Spot Pricing
    * Azure Policy
        * Policy definitions
        * Initiatives
        * Compliance view
        * Deny
        * DeployIfNotExists
        * See also Resource Manager
* AI/ML
    * Azure AI Services: Vision, Speech, Language, Search
    * Azure Machine Learning: workspaces, pipelines, compute clusters
    * Azure Databricks: collaborative analytics
    * Azure Synapse Analytics: big data, warehousing
* IoT
    * Azure IoT Hub
    * Azure IoT Edge
* Physical Implementation of Azure

TODO: Cross-cutting tagging system. Tags needed: Compute, Storage, Networking, Identity, Security, Governance, Cost, Monitoring, Architecture, Migration
