# Push and Pull Messaging
One foundational concept for Azure integration is push versus pull messaging.

Push and Pull are both forms of [pub-sub](Azure-Integration-PubSub) messaging. There's a publisher, a message, a topic, a subscriber, and a broker. These are discussed at more detail in [Pub-Sub](Azure-Integration-PubSub).

## Push Delivery
In push delivery, the subscriber responds immediately when the message arrives, interrupting whatever they're currently doing.

Or at least they should; "immediately" is a strong word. There will be HTTP latency delays, and a little delay for processing the message. But the subscriber will respond as soon as possible, and will put aside all other work to respond to the push message.

## Pull Delivery
In pull delivery, the subscriber checks the queue for another message once it's finished processing the previous one.

It might even deliberately leave messages in the queue: accumulating low-priority requests during the day, for example, to process them as a batch job at night, [when compute is cheaper](Azure-Implement-Native#azure-batch-processing).

## You Can Use Both
A service isn't limited to subscribing by push delivery or by pull delivery, and will normally subscribe to some events as pull and others as push. "The system is going down for reboot in 30 seconds" requires a very different kind of response from "there's another record to be processed in a batch job tonight."

## Push or Pull is Fixed (Sort Of)
Azure has two families of broker: those that always send [push](Azure-Integration-PushPull#push-delivery) messages about the topic in question; and those that always send [pull](Azure-Integration-PushPull#pull-delivery) ones.

Under the hood, Push notifications are implemented as HTTP messages, while Pull notifications are implemented as messages added to queues. This is why a broker has to be either Push or Pull, rather than allowing both. Most cloud estates will use at least one Push broker and at least one Pull one.

### Push-Only
The following brokers use Push notification:
* [Event Grid](Azure-Integration-EventGrid) -- sort of, [see below](Azure-Integration-PushPull#Event-Grid-and-Pull)
* [Logic Apps](Azure-Integration-LogicApps)
* [Webhooks](Azure-Integration-Webhooks)

### Pull-Only
The following brokers use Pull notification:
* [Service Bus](Azure-Integration-ServiceBus)
* [Queue Storage](Azure-StorageTypes-Queues) when used for integration
* [Event Hub](Azure-Integration-EventHub), technically not a broker, but certainly an integration tool; uses a many-to-one data transmission model that resembles Pull

### Event Grid and Pull
[Event Grid](Azure-Integration-EventGrid) is natively Push, but through its namespaces, it implements a unique "Stream Pull mode."

Stream Pull mode is not comparable to the Pull behavior offered by [Service Bus](Azure-Integration-ServiceBus), [Storage Queues](Azure-StorageTypes-Queues), and the [Event Hub](Azure-Integration-EventHub). Instead, the vision of Stream Pull is that the publisher continually sends out messages, and the subscriber processes only the messages it can find the time to respond to.

_A subscriber can miss a message on a topic entirely,_ when using Event Grid in Stream Pull mode!

There's no FIFO guarantee in Stream Pull mode; and messages do not persist.

This lines up with Event Grid's nature as a near-real-time system, more about control of entities (software or hardware) than about transferring data. See the [Event Grid article](Azure-Integration-EventGrid) for more details.