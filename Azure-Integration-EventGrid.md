# Event Grid
Event Grid is a [Push-notification](Azure-Integration-PushPull#push-only) [PaaS](CloudPhilosophy-TypesAndEstates#paas) [message broker](Azure-Integration-PubSub#publisher-subscriber-broker-topic), using the [Publish-Subscribe, or Pub-Sub, design pattern](Azure-Integration-PubSub). (Or at least, it's normally push-notification. [See below.](Azure-Integration-EventGrid#Pull-Mode) Like all message brokers, it receives messages from one service (whether your own [microservice](Azure-Implement-Architectures-Microservices) or an Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) service) and transmits them to one or more other services (again whether your own or Azure's).

Among the AZ-900 [integration options](Azure-Integration), Event Grid is unique for having all three of the following:
* [Near-Real-Time](Azure-Integration-EventGrid#Near-RealTime) behavior, getting as close to real-time communication as possible
* Having both a standard Push mode and [something similar to Pull mode](Azure-Integration-EventGrid#Stream-Pull-Mode)
* Being able to deliver its near-real-time behavior even in low-bandwidth environments.

[The other five integration options](Azure-Integration#achieving-integration) are about transferring data. Event Grid is about command and control, whether of software modules or of robots in the [Internet of Things](Azure-Integration-EventGrid#IoT).

## Near-Real-Time
"Near-real-time" is a technically correct way of saying "real-time." Event Grid offers latency in the tens of milliseconds within a [Region](Azure-PhysicalImplementation#Regions), hundreds of milliseconds worldwide. Latencies measured in the seconds will only occur on slow connections.

## Low Bandwidth
The rest of Azure -- especially the [Service Bus](Azure-Integration-ServiceBus) -- assumes high bandwidth. Microsoft even [lays physical fiber](Azure-Networking-Connectivity-ExpressRoute) to make sure that this assumption is true.

But Event Grid is designed from the ground up to operate in environments where little bandwidth is available. Its messages are very short, little more than implementations of the [Command pattern](https://en.wikipedia.org/wiki/Command_pattern). Event Grid messages don't implement the [Queue-Blob pattern](Azure-StorageTypes-Queues#Message-Size-and-Structure) used by [Storage Queues](Azure-StorageTypes-Queues).

## Two Modes
### Push Mode
Event Grid's default Push mode provides near-real-time messaging to all subscribers to a topic.

It can send messages in two formats: HTTP (used by [all Azure integration options](Azure-Integration#achieving-integration)), which it uses in most cases; and [MQTT](https://en.wikipedia.org/wiki/MQTT), an open-source [pub-sub](Azure-Integration-PubSub) standard designed for low-bandwidth environments, which it uses in certain [IoT](Azure-Integration-EventGrid#IoT) contexts. Many cloud estates will use Event Grid but not MQTT.

### Stream Pull Mode
Event Grid is natively [Push](Azure-Integration-PushPull#push-delivery), but through its namespaces, it implements a unique "Stream Pull mode."

Stream Pull mode -- generally just called "Pull mode" in recent Microsoft documentation -- is not comparable to the Pull behavior offered by the [Service Bus](Azure-Integration-ServiceBus). Nor is it very similar to the [Event Hub](Azure-Integration-EventHub)'s Pull mode, which is also sometimes called Stream Pull.

Instead, in Event Grid's Stream Pull mode, the publisher continually sends out messages, and the subscriber processes only the messages it can keep up with.

_A subscriber can miss a message on a topic entirely,_ when using Event Grid in Stream Pull mode!

There's no FIFO guarantee in Stream Pull mode; and messages do not persist. And this method isn't queue-based.

Stream Pull mode is not appropriate as a substitute for the [Service Bus](Azure-Integration-ServiceBus) or [Logic Apps](Azure-Integration-LogicApps), and many cloud estates won't use it at all.

But it lines up with Event Grid's nature as a near-real-time system, more about control of entities (software or hardware) than about transferring data.

## Use Cases
### [IoT](Azure-IoT)
Push-mode communications, messages that can be lost in pull mode, near-real-time behavior, and an assumption of narrow bandwidth, make Event Grid excellent for a unique use case: the [Internet of Things](Azure-IoT). Microsoft's training materials present Event Grid as an almost purely IoT-specific tool.

As discussed [in that article](Azure-IoT), the Internet of Things fizzled out among consumers, but proved to be an excellent way of organizing a factory, where every "thing" connected to the local network is under active management and can be kept up to date.

As such, Event Grid is routinely used as an industrial control component, managing factories with heavy automation. And it can be useful in other situations similar to managing a factory: any situation where you need direct control and immediate response.

### Implementing Azure in Azure
Event Grid is used extensively under the hood, in Azure's internal implementation.

When some property of a cloud estate changes -- [a VM is created or destroyed](Azure-Implement-VMs-Deployment#vm-scale-sets), a [blob](Azure-StorageTypes-Blobs) is uploaded, a [Key Vault](Azure-IAS-Encrpyt-KeyManagement#KeyVault) secret changes, when any of countless other things happen -- Azure's internal Event Grid sends out updates to many other Azure services in your estate, and to parts of the Azure cloud taken as a whole.

This is Event Grid's original use case. It was created for Microsoft's internal use first; then, it was made available to customers, and turned out to have other applications.

### DevOps and process automation
Event Grid can be used to automate CI/CD (Continuous Integration / Continuous Deployment) pipelines, and to propagate administrative changes in your cloud estate, making the lives of your DevOps personnel much easier.

### The Command Pattern
Whenever you need to implement the [Command pattern](https://en.wikipedia.org/wiki/Command_pattern) across a microservice boundary, or between one of your [microservices](Azure-Implement-Architectures-Microservices) and an Azure service, the Event Grid is the way to do it. A cloud estate might even want to have a microservice subscribe to an Event Grid event that it itself publishes, although there you'll need to be wary of endless loops.

### SaaS Integration
Many SaaS products implemented in the Azure cloud have Event Grid topics, and can be subscribed to if desired by parts of your cloud estate.