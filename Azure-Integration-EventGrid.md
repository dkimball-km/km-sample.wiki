# Event Grid
Event Grid is a [Push-notification](Azure-Integration-PushPull#push-only) [PaaS](CloudPhilosophy-TypesAndEstates#paas) [message broker](Azure-Integration-PubSub#publisher-subscriber-broker-topic), using the [Publish-Subscribe, or Pub-Sub, design pattern](Azure-Integration-PubSub). (Or at least, it's normally push-notification. [See below.](Azure-Integration-EventGrid#Pull-Mode) Like all message brokers, it receives messages from one service (whether your own [microservice](Azure-Implement-Architectures-Microservices) or an Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) service) and transmits them to one or more other services (again whether your own or Azure's).

Event Grid is unique for its focus on getting as close to real-time communication as possible; this is called "near-real-time behavior." It's unique for having both a standard Push mode and [something similar to Pull mode](Azure-Integration-EventGrid#Stream-Pull-Mode). Although, as discussed below, its Pull mode is not at all interchangeable with the [Service Bus](Azure-Integration-ServiceBus), [Storage Queues](Azure-StorageTypes-Queues), or the [Event Hub](Azure-Integration-EventHub).

And it's unique for a focus on near-real-time behavior in low-bandwidth environments.

[The other five integration options](Azure-Integration#achieving-integration) are about transferring data. Event Grid is about command and control, whether of software modules or of robots in the [Internet of Things](Azure-Integration-EventGrid#IoT).

## Near-Real-Time
"Near-real-time" is a pedantically correct way of saying "real-time." Event Grid messages won't reach the subscriber in the same quantum of [Planck time](https://en.wikipedia.org/wiki/Planck_units) as they're sent out from the publisher, but they're as close as it's feasible to get them.

And yet, this ends up being on the familiar scale of milliseconds to seconds; Planck units are far too ambitious. Latency in Event Grid can be tens of milliseconds within the Azure cloud; hundreds of milliseconds across regions; and sometimes even seconds, when a connection is slow.

## Low Bandwidth
The rest of Azure -- especially the [Service Bus](Azure-Integration-ServiceBus) -- assumes high bandwidth. Microsoft even [lays physical fiber](Azure-Networking-Connectivity-ExpressRoute) to make sure that that assumption's true.

But Event Grid is designed from the ground up to operate in environments where little bandwidth is available. As such, its messages are very short, little more than implementations of the [Command pattern](https://en.wikipedia.org/wiki/Command_pattern). Event Grid messages normally don't implement the [Queue-Blob pattern](Azure-StorageTypes-Queues#Message-Size-and-Structure) used by [Storage Queues](Azure-StorageTypes-Queues).

## Two Modes
### Push Mode
Event Grid's default Push mode provides near-real-time messaging to all subscribers to a topic. It can send messages in two formats, standard HTTP (used by [all Azure message brokers](Azure-Integration#achieving-integration)) and [MQTT](https://en.wikipedia.org/wiki/MQTT), an open-source [pub-sub](Azure-Integration-PubSub) standard designed for low-bandwidth environments.

### Stream Pull Mode
Event Grid's Stream Pull mode, used through its Namespaces, is a recent feature, introduced in 2023. It presents the subscriber with every message on the topic, and the subscriber keeps up with as many of these messages as it can.

This version of Pull messaging is not queue-based. It has no FIFO guarantee at all. Messages don't persist.

_A subscriber might miss a message on a topic entirely_, when Event Grid's Stream Pull mode is in use!

This lines up with its nature as a near-real-time system; Event Grid's Pull mode is not meant as a substitute for the [Service Bus](Azure-Integration-ServiceBus).

## Use Cases
### [IoT](Azure-IoT)
Push-mode communications, messages that can be lost in pull mode, near-real-time behavior, and an assumption of narrow bandwidth, make Event Grid excellent for a unique use case: the [Internet of Things](Azure-IoT). Microsoft's training materials present Event Grid as an almost purely IoT-specific tool.

As discussed more [in that article](Azure-IoT), the Internet of Things fizzled out among consumers, but proved to be an excellent way of organizing a factory, where every "thing" connected to the local part of the Internet was under active management and could be kept up to date.

As such, Event Grid is routinely used as an industrial control component, managing factories with heavy automation. And it can be useful in other situations similar to managing a factory: any situation where you need direct control and immediate response.

### Implementing Azure in Azure
Event Grid is also used extensively under the hood, in Azure's internal implementation. When some property of a cloud estate changes -- [a VM is created or destroyed](Azure-Implement-VMs-Deployment#vm-scale-sets), a [blob](Azure-StorageTypes-Blobs) is uploaded, a [Key Vault](Azure-IAS-Encrypt-KeyVault) secret changes, when any of countless other things happen -- Azure's internal Event Grid sends out updates to many other Azure services in your estate, and to parts of the Azure cloud taken as a  whole.

This is Event Grid's primary use case. It was created for Microsoft's internal use first; then, it was made available to customers, and turned out to have other applications.

### DevOps and process automation
Event Grid can be used to automate CI/CD (Continuous Integration / Continuous Deployment) pipelines, and to propagate administrative changes in your cloud estate, making the lives of your DevOps personnel much easier.

### The Command Pattern
Whenever you need to implement the [Command pattern](https://en.wikipedia.org/wiki/Command_pattern) across a microservice boundary, or between one of your [microservices](Azure-Implement-Architectures-Microservices) and an Azure service, the Event Grid is the way to do it. A cloud estate might even want to have a microservice subscribe to an Event Grid event that it itself publishes, although there you'll need to be wary of endless loops.

### SaaS Integration
Many SaaS products implemented in the Azure cloud have Event Grid topics, and can be subscribed to if desired by parts of your cloud estate.