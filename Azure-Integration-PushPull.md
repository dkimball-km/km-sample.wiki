# Push and Pull Messaging
Azure integration tools use Push or Pull messaging, even those which aren't [messsage brokers](Azure-Integration-PubSub#publisher-subscriber-broker-topic) and don't implement the [Pub-Sub design pattern](Azure-Integration-PubSub).

## Push Delivery
In push delivery, the recipient responds as soon as it receives the message, setting aside all other work to respond to it.

## Pull Delivery
In pull delivery, the recipient checks the queue for messages when it can. It might even deliberately leave messages in the queue: accumulating low-priority requests during the day, for example, to process them as a batch job at night, [when compute is cheaper](Azure-Implement-Native#azure-batch-processing).

## You Can Use Both
A service can receive messages through both Push and Pull delivery, and will often want to use both. "The system is going down for reboot in 30 seconds" requires a very different kind of response from "there's another record to be processed in a batch job tonight."

## Push or Pull is Fixed
Most Azure integration services communicate in either [push](Azure-Integration-PushPull#push-delivery) or [pull](Azure-Integration-PushPull#pull-delivery) mode; the one exception is [Logic Apps](Azure-Integration-LogicApps), which are as much a programming language as anything else.

Push notifications are generally implemented as HTTP messages, while Pull notifications are generally messages added to queues. Most cloud estates will use at least one Push integration tool and at least one Pull one; a large cloud estate might use all six of the integration services described on the AZ-900, and more besides.

### Push-Only
Of the integration services in the AZ-900, the following use Push notification:
* [Event Grid](Azure-Integration-EventGrid) -- but see also its unique [Stream Pull mode](Azure-Integration-EventGrid#stream-pull-mode)
* [Webhooks](Azure-Integration-Webhooks)

### Pull-Only
The following use Pull notification:
* [Service Bus](Azure-Integration-ServiceBus)
* [Queue Storage](Azure-StorageTypes-Queues)
* [Event Hub](Azure-Integration-EventHub), although it generally pulls information from outside your estate

### Both
Logic Apps can be set up in ways that resemble both Push and Pull notification; and they can both respond to Push messages, and trigger Pull operations from a queue. So they belong in their own category:
* [Logic Apps](Azure-Integration-LogicApps)