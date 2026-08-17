# API Management
Azure API management is a key part of [IAS (Identity, Access, and Security)](Azure-IAS); its API Gateway is important as a [networking performance tool](Azure-Networking-Performance); and because it's part of how your estate and the wider world interoperate, it's part of [Integration](Azure-Integration). It's not in the AZ-900's training materials at all, but it's on the test in all three of these areas.

# What Are APIs?
APIs allow two programs to communicate with each other over the Internet in a structured manner. They are to programs what HTTP traffic is to Web browsing. And many programs will communicate through HTTP as well.

# API Gateway
API Gateway sits between the programs running on your estate's [compute](Azure-Implement-Compute), and the outside programs trying to talk to them. It inspects all traffic between the two, enforcing version control and excluding suspicious requests. This most often means that it limits what outside programs can ask of your compute, but it also inspects, directs, and regulates any API requests that your cloud sends out to the wider world. Such API requests are common in [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) and [multi-cloud](CloudPhilosophy-TypesAndEstates#multi-cloud) estates.

API Gateway can integrate closely with [Application Gateway](Azure-Networking-Performance-ApplicationGateway).

It can be deployed as a service within the Azure cloud, or self-hosted as a [container](Azure-Implement-Native-Containers), most often deployed to [Kubernetes](Azure-Implement-Native-Containers#azure-kubernetes-services-aks). A containerized API Gateway can be given more processing power when it needs it -- when traffic gets heavy -- and can even be parallelized as a [Kubernetes pod](Azure-Implement-Native-Containers#kubernetes-pods).

## Authentication Methods
API Gateway makes sure that the incoming request is known to your cloud, and has a right to make the request it's making. This requires it to use one of the [Authentication Methods](Azure-IAS-SecuringIDs-AuthMethods) involved in [Securing Identity](Azure-IAS-SecuringIDs), and to check security certificates.

The most usual [authentication method](Azure-IAS-SecuringIDs-AuthMethods) for the API Gateway is [OAuth](Azure-IAS-SecuringIDs-AuthMethods#OAuth).

## Other API Gateway Security and Authentication
The following three subjects are out of scope for the AZ-900... mostly. But you need to know that API Gateway uses them, and what it uses them for:

### API Keys
These are authentication credentials, which the outside system obtains and saves. When an API call is made, it presents its key, which the API Gateway inspects and accepts or rejects. These keys prove that the outside system has a right to use this particular API call.

API Gateway also tracks its own API keys, for cases where your cloud estate calls a third-party API. These keys are normally stored in your estate's [Azure Key Vault](Azure-IAS-Encrpyt-KeyManagement#KeyVault).

### JWT (JSON Web Tokens)
These identity tokens confirm that the outside system is what it claims to be; they're part of [OAuth authentication](Azure-IAS-SecuringIDs-AuthMethods#OAuth). A call from an outside system must present a correct JWT credential before it can even attempt to present an API key.

When calling an outside system, API Gateway gets a [JSON web token (JWT)](https://en.wikipedia.org/wiki/JSON_Web_Token) for your estate's [Key Vault](Azure-IAS-Encrpyt-KeyManagement#KeyVault) to prove its [OAuth credentials](Azure-IAS-SecuringIDs-AuthMethods#OAuth), and presents it as part of the API request.

### Rate Limiting
As a further security measure, and as a performance measure as well, the API Gateway limits how many API requests a given outside system can make in a given amount of time. This is called Rate Limiting.

APIs calling out to the wider world should be written with an awareness that they might find themselves rate-limited.

## Ways of Getting API Gateway
Add it to your [cloud estate](CloudPhilosophy-TypesAndEstates#cloud-estates) as a service.

## Networking Layer
[Layer 7](https://en.wikipedia.org/wiki/OSI_model#Layer_7:_Application_layer), Application.

API Gateway manages APIs in the same way that [Application Gateway](Azure-Networking-Performance-ApplicationGateway) manages general networking requests. It operates at the same level, at Layer 7.

## Alternatives
Only the API Gateway-equivalents of other clouds: AWS API Gateway, GCS Apigee.

## Other Core Performance Tools
[Load Balancer](Azure-Networking-Performance-LoadBalancer) distributes vetted traffic among [healthy](Azure-MgmtGov-Tools-ServiceHealth), parallelizable [compute resources](Azure-Implement-Compute).

[Application Gateway](Azure-Networking-Performance-ApplicationGateway) sorts incoming packets based on the URL they're directed to, sending them to the right part of your cloud estate.

[Front Door](Azure-Networking-Performance-FrontDoor) caches outgoing content in the [Region](Azure-PhysicalImplementation#Regions) nearest the user, to deliver it more quickly with less use of bandwidth.

[Traffic Manager](Azure-Networking-Performance-TrafficManager) sends incoming network traffic to the [Region](Azure-PhysicalImplementation#Regions) under the least load. Of the four core performance tools, it's the most similar to Load Balancer.

## Scale
[Estate](CloudPhilosophy-TypesAndEstates#Estates) or [Region](Azure-PhysicalImplementation#Regions).

# API Management Plane
Outside the scope of the AZ-900.

This is how you control and configure the API Gateway, telling which kinds of API requests to examine and potentially accept, which ones to exclude entirely, and where, within your system, a given kind of API request should go.

# API Developer Portal
Outside the scope of the AZ-900.

A reference website that Azure generates, with automatically-generated documentation of your APIs. Vital for a running cloud estate.