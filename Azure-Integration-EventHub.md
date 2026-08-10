# Event Hub
Event Hub is a [PaaS](CloudPhilosophy-TypesAndEstates#PaaS) stream-ingestion service, comparable to Apache Kafka, AWS Kinesis, or Google Pub/Sub Lite. It's not a [message broker](Azure-Integration-PubSub#Publisher-Subscriber-Broker-Topic), not [Pull-notification](Azure-Integration-PushPull#Pull-Only), and doesn't implement the [Pub-Sub design pattern](Azure-Integration-PubSub). But the AZ-900 training materials discuss it in the same context as the message brokers; and it's unquestionably an [integration](Azure-Integration) tool.

It's a many-to-one service, with many publisher-like data sources and only one subscriber for all of them. Most of the time, the subsciber is in your [cloud estate](CloudPhilosophy-TypesAndEstates#cloud-estates), but the publishers are not, which is why calling them publishers is imprecise. Event Hub collates very large amounts of data from these semi-publishers, and presents that information to the subscriber service for consumption.

[Event Grid](Azure-Integration-EventGrid) was a refinement of the [Service Bus](Azure-Integration-ServiceBus) for certain contexts; Event Hub was not a similar refinement of Event Grid. Nor is Event Hub faster than Event Grid, although it's not slower either; both services are very fast. Rather, Event Hub requires less setup work, and doesn't have various options that are necessary for Event Grid tasks and unnecessary for Event Hub ones.

[As discussed below](Azure-Integration-EventHub#Event-Hub-And-Event-Grid-Are-Complementary), Event Hub and [Event Grid](Azure-Integration-EventGrid) often complement each other, and are often used in tandem in the same cloud estate.

## Use Cases
Once in a while, a large cloud estate encounters a situation where they have a large number of small, well-defined data packets that they need to process quickly. Lots of data flows in one direction; little to none flows in the other; and while the contents of the packets -- including the date and time of the original event -- matter intensely, the metadata of the packets doesn't matter much at all.

Weather monitoring networks are a clear example of this: tens of thousands of monitors, millions of readings per second, and all of it goes to a single place. ATM networks, payment processors, and live-service games are also use cases for Event Hub.

Most of these use cases are part of the [Internet of Things (IoT)](Azure-IoT), which, while not very important in the consumer-facing world, is a key part of modern industrial robotics.

And most of these use cases overlap with [CosmosDB](Azure-StorageTypes-Databases-CosmosDB). If CosmosDB is in use, Event Hub is likely to be in use as well. While if you're using Event Hub, you almost certainly need CosmosDB to store the data it receives.

## Use Non-Cases
Event Hub has no role in small cloud estates, and only a narrow role even in the biggest of them. It will never be your only [integration service](Azure-Integration), and will rarely be used in situations where both the publishers and the subscriber are part of your cloud estate.

## Event Hub and Event Grid are Complementary
Event Hub is often used in tandem with Event Grid, especially in [Internet of Things (IoT)](Azure-IoT) contexts. Imagine a highly robotized, highly automated car factory. Event Grid allows the robots to talk to each other, signaling the kind of car chassis that's coming down the production line, and what operations need to be done on it. Event Hub passively monitors the health of the robots, sending data to a central monitoring service to report when a gear is getting sticky or an electrical fault occurs.

## Stream Ingestion and Stream Pull
Event Hub's stream ingestion superficially resembles [Event Grid's Stream Pull mode](Azure-Integration-EventGrid#stream-pull-mode), but they serve very different purposes; there's almost no overlap between their use cases.

The biggest difference is that Event Hub doesn't miss the content it receives, barring software errors, cut network cables, or severe, multiple-orders-of-magnitude slowdowns. But Event Grid in Stream Pull mode will miss a lot of messages, treating them as more or less optional.

You would never want to use Event Grid's Stream Pull mode for an ATM network, but Event Hub is very well suited for such a task. While using Event Hub to control a factory robot would be like digging a hole in your garden with a hammer: you could do it, and it would be easier than using your bare hands, but there are better tools for that.

## Technical Constraints
Event Hub is absolutely not a [Push broker](Azure-Integration-PushPull#push-delivery), but calling it a [Pull broker](Azure-Integration-PushPull#pull-delivery), or a [broker](Azure-Integration-PubSub#Publisher-Subscriber-Broker-Topic) of any sort, is misleading.

Event Hub assumes one and only one subscriber for large numbers of publishers; it can't produce events in the subscriber, or generate events that go out to other services. It offers no FIFO guarantee and no dead-letter queue.

Like [Event Grid](Azure-Integration-EventGrid), it can only send short messages of well-defined kinds. It can't use the [queue-blob pattern](Azure-StorageTypes-Queues#message-size-and-structure) like [Storage Queues](Azure-StorageTypes-Queues), or transmit large quantities of information in the packet itself like the [Service Bus](Azure-Integration-ServiceBus). Unlike Event Grid, it can't be used for multi-directional, near-real-time command and control.

Event Hub has no role to play in small cloud estates, and only a narrow role even in the biggest of them. But for its specialized task, it's indispensable.