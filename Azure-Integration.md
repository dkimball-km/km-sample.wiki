# Integration Services
Integration is the final piece of the puzzle that begins with [compute](Azure-Implement-Compute). You have [running code](Azure-Implement). You have [storage for its data](Azure-Storage). You have [networking](Azure-Networking), so the modules of your application can see each other.

And if you've read through this wiki in order, you've probably already spotted some of the ways in which your modules can communicate.

The task of getting your modules talking to each other, of integrating your cloud estate into a single application, is called Integration. The Microsoft Learn training materials for the AZ-900 don't discuss Integration in its own section, but it's one of the six pillars of the Azure cloud, and it's discussed extensively elsewhere. It's also on the test, sometimes quite prominently. It's a small but vital subject.

# Key Concepts
Integration has certain cross-cutting ideas that it's important to understand. Consult these articles:
* [Pub-Sub pattern](Azure-Integration-PubSub)
* [Push and Pull Messaging](Azure-Integration-PushPull)

# Achieving Integration
Azure offers the following integration solutions:
* [Service Bus](Azure-Integration-ServiceBus), which brokers messages among your [microservices](Azure-Implement-Architectures-Microservices) and Azure's services. It's robust and enterprise-grade, where [Queue Storage](Azure-StorageTypes-Queues) accepts weak guarantees and little logging in exchange for efficiency and speed
* [Event Grid](Azure-Integration-EventGrid), lightweight messaging for [event-driven programming](https://en.wikipedia.org/wiki/Event-driven_programming), used all over the Azure cloud's internals
* [Event Hub](Azure-Integration-EventHub), which specializes in big-data streams; a natural fit if you're using [CosmosDB](Azure-StorageTypes-Databases-CosmosDB)
* [Logic Apps](Azure-Integration-LogicApps), a very recent feature as of 2026, which use pre-built connectors to give a plug-and-play element to your existing [microservices](Azure-Implement-Architectures-Microservices) and Azure's services
* [Webhooks](Azure-Integration-Webhooks), the cross-system HTTP equivalent of the [Event Grid](Azure-Integration-EventGrid); used whenever your cloud estate is notifying or being notified by something outside itself, as with [DevOps](https://en.wikipedia.org/wiki/DevOps) or [APIs](Azure-Networking-Performance-APIManagement#what-are-apis)
* [Queue Storage](Azure-StorageTypes-Queues) is not normally suitable for integration -- it's a little too minimalistic, a little too fast and lightweight -- but it has its moments.

# Defending Integration
The negative, protective side of integration is [API Management](Azure-Networking-Performance-APIManagement). You don't want to integrate with some shady bitcoin miner who'll put your hardware to work and keep the profits for himself, or with someone who requests the SSNs and billing information of all of your customers to be sent to his server overseas. API Management protects you this way, removing risks while keeping your [estate](CloudPhilosophy-TypesAndEstates#cloud-estates) functioning.

# Highly Relevant Tools
[Functions](Azure-Implement-Native-Functions) within your [compute](Azure-Implement-Compute) options, and [Files or Fileshares](Azure-StorageTypes-Files) and [Queues](Azure-StorageTypes-Queues) within [storage](Azure-StorageTypes), are particularly useful for integration.