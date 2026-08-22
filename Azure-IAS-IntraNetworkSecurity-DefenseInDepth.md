# Defense in Depth
Like [Zero Trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust), this is a design philosophy, implemented by a variety of products.

Every system has data that it needs to keep safe from attackers. Even if you're only making an online game, you don't want to leak your users' passwords and billing information.

The goal of defense in depth is two-part:
* First, to recognize that you already have many layers that must be penetrated, before your estate's kernel of valuable information can be stolen.
* Second, to harden each of those layers against attack, striking the right balance between "safe against attacks" and "convenient for legitimate users."

And there are seven layers that an attacker must penetrate. These are as follows, with notes on each as to what Azure provides:

## Physical Security
Physical security is wildly out of scope for a DevOps developer or a company evaluating cloud software architecture, but it's the fundamental security without which all other forms are impossible. An unimpeded attacker can perform physical packet-sniffing attacks or force personnel to hand over passwords, and so get through the rest of the security levels effortlessly.

But when rule of law is stable (or when it's collapsed so completely that a company can raise its own army), physical security is a solved problem for a DevOps engineer. (It's not solved for the cloud provider, but that's what you pay them for! This is an aspect of the [Shared Responsibility Model](CloudPhilosophy-SharedResponsibility).)

Two small aspects of physical security are that data centers are built in out-of-the-way places, and that they're not open to visitors.

## Identity and Access
This and the other layers are software, for good and ill: layers where intrusions are possible from far away, and can go undetected if you're not careful.

At this layer, we ensure that [identities are secure](Azure-IAS-Identity), that access is granted [only where appropriate](Azure-IAS-ConditionalAccess), and that sign-in events are [logged](Azure-MgmtGov-Tools-Monitor#Logs).

We also control access to cloud infrastructure, and to change control for our application, as part of [least-privilege access](Azure-IAS-IntraNetworkSecurity-ZeroTrust#use-least-privilege-access).

By some estimates, 80-90% of breaches occur through compromised credentials. No layer should be neglected, but this one is particularly worthy of attention.

[Azure Identity Protection](Azure-IAS-IdentityProtection) helps in this area, by detecting impossible travel, malware-linked IPs, and unfamiliar sign-ins; and by detecting and rejecting leaked credentials. [MFA](Azure-IAS-SecuringIDs-AuthMethods#mfa) or [passwordless](Azure-IAS-SecuringIDs-AuthMethods#passwordless) authentication methods help as well.

## Perimeter
The [network perimeter layer](https://github.com/dkimball-km/km-sample/wiki/Azure-IAS-NetworkControls), or Network Controls, is about protection against intruders who don't have a user's credentials. It hardens and limits the points at which the network interacts with the wider world.

DDoS attacks are a classic perimeter-layer threat. So are the sorts of threats that a perimeter firewall defends against. You don't want someone to be free to run username and password combinations against your identity layer forever, for example.

Azure's cloud perimeter includes:
* [DDOS protection](CloudPhilosophy-Benefits-SecurityAndGovernance#external-threat-protection), provided by [Microsoft Defender for Cloud](Azure-IAS-Defender)
* [Azure Firewall](Azure-Networking-Filtering#azure-firewall)
* The Web Application Firewall (WAF) in [Application Gateway](Azure-Networking-Performance-ApplicationGateway)
* [Front Door](Azure-Networking-Performance-FrontDoor)
* [Traffic Manager](Azure-Networking-Performance-TrafficManager)

Using [private endpoints](Azure-Networking-Endpoints#private-endpoint) strengthens your cloud perimeter: if the outside world can't see an endpoint at all, you don't have to secure it against the outside world. (But you still need to secure it against [possible internal threats](Azure-IAS-IntraNetworkSecurity-ZeroTrust).)

## Network
Here we look at security within our network: if one node is compromised, what happens to the others? This is where [Zero Trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust) is an important principle.

For network security, we need:
* [Default-Deny network access](Azure-IAS-NetworkControls#default-allow-and-default-deny)
* [Limited communication among resources](Azure-Networking-IsolationAndSegmentation)
* Securing connections to our on-premises network, in a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) estate
* Restricting inbound and outbound network [traffic](Azure-Networking-Filtering) and [access](Azure-Networking-Connectivity) to the minimum that lets the network function.

To create these restrictions, and create internal network barriers and checkpoints, Azure provides [Network Security Groups (NSGs)](Azure-Networking-Filtering#network-security-groups), [Azure Firewall](Azure-Networking-Filtering#azure-firewall), [Private](Azure-Networking-Endpoints#private-endpoint) and [Service Endpoints](Azure-Networking-Endpoints#service-endpoint), [VNet Peering](Azure-Networking-Connectivity#vnet-peering), [Route Tables](Azure-Networking-Routing#route-tables), and [Just-In-Time access](Azure-IAS-IntraNetworkSecurity-ZeroTrust#use-least-privilege-access).

## Compute
Unpatched and improperly secured systems create risks of intrusion; malware running on our system is a disaster; someone hacking our system to mine crypto is less disastrous than someone making a copy of our stash of PHI, but they're still directly picking our pocket.

At this layer, we ensure that our systems are patched and up-to-date; that our [VMs](Azure-Implement-VMs) and [native compute resources](Azure-Implement-Native) are secure; that we've implemented endpoint protection; and that we keep a suitable eye on our compute, to make sure it's not allowed to do whatever it pleases.

Here Azure provides [Microsoft Defender for Cloud](Azure-IAS-Defender), automatic patching, endpoint protection, secure VM images, and [Just-In-Time access](Azure-IAS-IntraNetworkSecurity-ZeroTrust#use-least-privilege-access).

It also provides [Azure Advisor](Azure-MgmtGov-Tools-Advisor) to spot possible dangers, [Azure Policy](Azure-MgmtGov-Policy) to establish rules to mitigate them, and [Azure Monitor](Azure-MgmtGov-Tools-Monitor) to show if something has gone wrong nonetheless.

## Application
When we're doing software development, we need to keep security in mind from the beginning.

Every team should make its applications secure by default, using industry-standard best practices. Azure provides tools that facilitate some of this, like [Azure Key Vault](Azure-IAS-Encrypt-KeyManagement#key-vault), which allows us to store encryption keys and other application secrets.

Other useful tools include [Managed Identities](Azure-IAS-IdentityTools-EntraID#managed-identities), [App Service](Azure-Implement-Native#azure-web-apps-app-services) authentication, the Web Application Firewall (WAF) in [Application Gateway](Azure-Networking-Performance-ApplicationGateway), and a variety of static code analysis tools -- although these last are outside the scope of the AZ-900.

## Data
The other layers of security are pointless if our data itself is exposed to the world. Regulatory compliance is often a question here as well.

Here we need both [encryption at rest](Azure-IAS-Encrypt#encryption-at-rest) and [encryption in transit](Azure-IAS-Encrypt#encryption-in-transit), and possibly even [encryption in use](Azure-IAS-Encrypt#encryption-in-use). [Azure Key Vault](Azure-IAS-Encrypt-KeyManagement#key-vault) can secure our data's keys and secrets, just as it does our application's.

We also need [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC), to limit who can read what data; and [Isolation and Segmentation](Azure-Networking-IsolationAndSegmentation), to limit who can even see that certain data does or doesn't exist.

Azure also provides an option for "soft delete," making records in storage immutable but marking them as deleted. This can protect against tampering with audit logs.