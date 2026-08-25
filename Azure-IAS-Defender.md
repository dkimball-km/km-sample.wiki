# Microsoft Defender for Cloud
Microsoft Defender for Cloud is a turnkey solution for cloud security. It can't do everything; but if your estate and its identities have been set up properly, respecting [Zero Trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust), [Defense in Depth](Azure-IAS-IntraNetworkSecurity-DefenseInDepth), and [Isolation and Segmentation](Azure-networking-IsolationAndSegmentation), Defender for Cloud can do a great deal of the rest.

It watches for threats; it provides recommendations and alerts, to help an organization improve its security posture; and it can even detect hacking as it occurs, and interrupt it in real time.

It acts as three things at once:
* A Cloud Security Posture Management (CSPM) platform
* A Cloud Workload Protection Platform (CWPP)
* A threat detection and response system

## One Control Plane
Defender for Cloud's dashboard acts as a single [Control Plane](Azure-MgmtGov-ControlAndDataPlanes#control-plane) for all security concerns in your estate.

## Three Basic Tasks
Defender for Cloud has three high-level tasks: assess, secure, and defend.

## Continuously Assess: CSPM
Defender for Cloud continually runs vulnerability assessments for VMs and container registries directly. Sub-modules like Defender for SQL and Defender for Endpoint  appraise other parts of the estate, and the central Defender for Cloud dashboard surfaces whatever they find.

(Defender for Endpoint also has a major role in halting suspicious processes, but a submodule of Defender for Cloud can do multiple things at once, and fit into multiple sub-domains of Defender for Cloud's tasks.)

Defender for Cloud can also comprehend, and can appraise in real time, [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) and [multicloud](CloudPhilosophy-TypesAndEstates#multi-cloud) resources.

This is CSPM, Cloud Security Posture Management.

## Secure: MCSB
Defender for Cloud builds on [Azure Policy](Azure-MgmtGov-Policy) and integrates with it. You can easily set up [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC) permissions and make other Azure Policy changes from within Defender for Cloud.

As resources are deployed, Defender for Cloud analyzes them and makes security recommendations. Defender for Cloud even offers a numerical grade, a Secure Score, so that teams can understand where they stand and which improvements they should prioritize.

This implements the guidelines of the MCSB, the Microsoft Cloud Security Benchmark.

## Defend: CWPP
Defender for Cloud provides real-time security alerts when it detects a possible attack in progress. It reports on the affected resources, and suggests remediation steps.

It can take active countermeasures, like cutting a connection, halting a process (through Defender for Endpoint), or even disabling an identity and logging it out (through [Continuous Access Evaluation](Azure-IAS-ContinuousAccessEvaluation)).

It provides "kill-chain analysis," showing how an attack began, what resources it affected, and what impact it had.

This lets Defender act as a CWPP, a Cloud Workload Protection Platform, as well as adding threat detection.

## Logging and Data Collection
Defender for Cloud includes logging and data collection tools designed to give further security insights. It sends its findings to [Log Analytics](Azure-MgmtGov-Tools-Monitor#Log-Analytics) in [Azure Monitor](Azure-MgmtGov-Tools-Monitor), while also displaying them on its own dashboard.

## Extensibility
As part of its CSPM role, Defender for Cloud can help to protect the non-Azure parts of a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) or [multi-cloud](CloudPhilosophy-TypesAndEstates#multi-cloud) estate, when used together with [Azure Arc](Azure-MgmtGov-Tools-Arc).

### Agentless Analysis
"Agentless" means that you don't have to install anything in the other system.

Defender for Cloud can probe the other parts of your [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) or [multicloud](CloudPhilosophy-TypesAndEstates#multi-cloud) by using APIs and configuration snapshots, examining metadata, and even taking snapshots of disks. It's not precisely what an attacker would do, but it's intentionally close.

With this approach, Defender for Cloud can detect vulnerabilities and risks, reporting them on its dashboard. It can appraise configurations and even scan VM disks for problems.

And it does it all seamlessly, without writing anything to the other cloud or system, or needing anything installed there.

### Extended Defense
When used with Azure Arc, and given suitable credentials, Defender for Cloud can provide CSPM recommendations for AWS resources, and can even perform compliance assessments on them.

Its Defender for Containers sub-module can protect EKS (Amazon Elastic Kubernetes Service) clusters, and its Defender for Servers can protect EC2 instances (Amazon Elastic Compute Cloud). Knowing the names of these services is outside the AZ-900's scope, but it's important to know that Defender for Cloud can reach across cloud boundaries, protecting all of your estate.

## Sub-Modules for Threat Detection
In the Azure cloud, Defender for Cloud natively detects threats in PaaS services, in [storage services](Azure-Storage), in [networks](Azure-Networking), and in various other areas.

Each area of concern is analyzed by a sub-module for Defender, named something like Defender for [SQL](Azure-StorageTypes-Databases-SQL) or Defender for [Key Vault](Azure-IAS-Encrypt-KeyManagement#key-vault). Microsoft favors names that make it obvious what's going on.

In each case, Defender for Cloud detects and handles threats, but its dashboard also surfaces recommendations. It will recommend which ports to close, for example, and will recommend using [Just-In-Time (JIT) access](Azure-IAS-IntraNetworkSecurity-ZeroTrust#use-least-privilege-access) for [VMs](Azure-Implement-VMs).

## Adaptive Application Controls
Adaptive Application Controls (AAC) provide an allowlist or whitelist for applications. They're outside the scope of the AZ-900.

When you deploy Defender for Cloud into your estate for the first time, AAC takes some time to learn what normal operations look like: which programs are normally run in your estate, and where and when they're run. It creates a whitelist from this.

Then, if something not on the whitelist starts running in the estate, AAC generates a warning, which will go to the Defender for Cloud dashboard and be seen by an administrator.

The administrator, seeing this warning, either approve the program just once, allow it (adding it to the whitelist), or deny it. The administrator can also remove programs from the whitelist at any time.

AAC can't halt processes on its own, but Defender for Endpoint can. Defender for Endpoint can be set up to halt every process not on the estate's allowlist/whitelist. And if Defender for Cloud detects a process behaving erratically or alarmingly, it will signal Defender for Endpoint to halt it; and Defender for Endpoint will halt it whether it's on the allowlist/whitelist or not.

Building and using an allowlist/whitelist is a defense against malware, crypto miners, and anything else that involves running a binary, even zero-day attacks.

But enforcement can come at a price in user convenience. Anyone who's done software development in a large organization will remember jumping through hoops to get Notepad++ and a diff tool installed.