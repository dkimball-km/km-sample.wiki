# Integration Services
These are the glue layer of Azure, which allow your cloud estate's services -- both user-written microservices and Azure's turnkey, PaaS services -- to talk among themselves.

"Talk among themselves" is a clumsy phrase, but this communication isn't limited to your microservices talking to other microservices you wrote, nor to Azure services talking to other Azure services. If it was, you'd never be able to write data to an Azure disk, or read data back from it!

And this gives a sense of how important integration services are. Without them, your microservices couldn't talk to each other.

## The Core Integration Services
The core Azure Integration Services are:
* The [Service Bus](Azure-Integration-ServiceBus), not to be confused with the 2000s Enterprise Service Bus
* [Event Grid](Azure-Integration-EventGrid)
* [Event Hub](Azure-Integration-EventHub)
* [Logic Apps](Azure-Integration-LogicApps)
* [API Management](Azure-Integration-APIManagement)
* [Webhooks](Azure-Integration-Webhooks)

## Closely Related Services
There are two other services that are highly relevant to Integration Services, even as they fall under different primary roles:
* [Storage Queues](Azure-StorageTypes-Queues)
* [Functions](Azure-Implement-Native-Functions)