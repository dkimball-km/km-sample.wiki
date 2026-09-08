# Endpoints
When they communicate through networks, Azure services -- whether ones you wrote, or ones Azure provides as a turnkey [PaaS](CloudPhilosophy-TypesAndEstates#paas) service -- communicate through endpoints.

This might mean communication within a [VNet](Azure-Networking-VNets) or one of its subnets; or communicating with an outside cloud; or with the wider world.

## Kinds of Endpoint
There are four kinds of endpoint, Public, Restricted, Service, and Private.

There's also the special consideration of [storage endpoints](Azure-Storage-Endpoints), which are always present for storage resources, and are discussed [elsewhere](Azure-Storage-Endpoints).

## Public Endpoint
An endpoint visible and accessible to the whole world, modulo Azure's [security policies](Azure-IAS). If your VNet needs to interact with arbitrary customers -- if you're hosting e-commerce, for example -- you'll need one public endpoint, but you won't need more than one.

All Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) resources have public endpoints.

And while the word "public" can sound alarming, public endpoints are still guarded by Azure's [security policies](Azure-IAS).

Azure public endpoints default to allowing outbound traffic but denying inbound.

## Restricted Endpoint
A Restricted endpoint is a subset of a public endpoint, with firewall rules applied. You provide an allowlist or whitelist -- a list of IP address ranges and/or VNet subnets that can access this endpoint -- and Azure blocks all other traffic coming into the endpoint.

This makes a Restricted endpoint easier to interact with than Private, but still much more restrictive than Public. Restricted endpoints are a good solution for talking with other clouds, or with other parts of a hybrid cloud estate. They're also suitable for interacting with other trusted partners with stable IP ranges of their own.

## Service Endpoint
Once you've created your VNet, you can create Service Endpoints, which give your VNet a private path to an Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) resource's public endpoint. These can be accessed from any Azure VNet; see below for cases when a service endpoint or a private endpoint is the better choice.

Service endpoints don't mean that the public endpoint ceases to exist, or even that it ceases to be accessible from your VNet. You may need code reviews to ensure that your microservices access the service endpoint rather than the public one.

## Private Endpoint
An endpoint entirely within your VNet, invisible from outside. Both your own resources and Azure's [PaaS](CloudPhilosophy-TypesAndEstates#paas) resources can be given private endpoints; you could create one private endpoint per VNet or subnet for each Azure resource, if you wanted to.

Private endpoints automatically integrate with private [DNS](Azure-Networking-DNS) zones, which are outside the scope of the AZ-900, but are often used in large cloud estates.

### Private Endpoints and [Cost Management](Azure-MgmtGov-CostManagement)
When you write data to a private endpoint in one [VNet](Azure-Networking-VNets), and read it out in another, Azure knows that this data is going to stay on its [network backbone](Azure-Networking#azures-network-backbone).

Because of that, saving data to a private endpoint in a given [Region](Azure-PhysicalImplementation#Regions), and reading it out from another private endpoint in the same Region, is free.

Transmitting data from one Region to another this way -- writing it to a private endpoint in the first Region, and reading it out of another in the second Region -- is much cheaper than sending the data as ordinary network traffic, because you're giving Azure a very hard guarantee that this data really is going to stay on the backbone.

Sending data to public endpoints, though, is charged at Azure's ordinary network-traffic rates.

# Service or Private Endpoints?
Creating a private endpoint creates a bit of management overhead, creating one more thing that can go wrong in your cloud estate. But using a service endpoint means that you're sending traffic out of your VNet. Only along the Azure [network backbone](Azure-PhysicalImplementation#Network-Backbone), not out into the public Internet; and it's encrypted traffic, not unencrypted -- but the traffic is still moving; it's still there. And it's not as cheap as communicating through private endpoints would be.

If you're using sufficiently sensitive data -- especially if you're already using a [Zero Trust architecture](Azure-IAS-IntraNetworkSecurity-ZeroTrust) and/or affected by meaningful regulatory compliance -- you should use a private endpoint. You should also use private endpoints if you're going to be sending out a lot of data, especially if it will cross [Region](Azure-PhysicalImplementation#Regions) boundaries.

But if you're not moving all that much data, and compliance isn't that much of an issue, a Service Endpoint is a defensible choice. Service Endpoints still have strict [security](Azure-IAS), and data moving between you and them is still quite private and still encrypted; your data is unlikely to leak or be hacked. And a Private Endpoint can be misconfigured in ways that a Service Endpoint can't.

Service endpoints are also an older solution than Private, so you're likely to see them in well-established Azure estates.

## [Storage Endpoints](Azure-Storage-Endpoints)
These can be public, restricted, or private. For how to address them, see [their article](Azure-Storage-Endpoints).