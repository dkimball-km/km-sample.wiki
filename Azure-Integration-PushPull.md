# Push and Pull Messaging
One foundational concept for Azure integration is push versus pull messaging.

Push and Pull are both forms of [pub-sub](Azure-Integration-PubSub) messaging. There's a publisher, a message, a message queue, and a subscriber.

## Push Delivery
In push delivery, the subscriber responds immediately when the message arrives, interrupting whatever they're currently doing.

Or at least they should; "immediately" is a strong word. There will be HTTP latency delays, and a little delay for processing the message. But the subscriber will respond as soon as possible, and will put aside all other work to respond to the push message.

The message queue spends most of its time empty, or at least it should. If there's a backlog of messages in a push queue, something has gone wrong, and the subscriber isn't going to be doing anything but responding to messages for a while.

[Event Grid](Azure-Integration-EventGrid) and [Webhooks](Azure-Integration-Webhooks) are Push services.

## Pull Delivery
In pull delivery, the subscriber checks the queue for another message once it's finished processing the previous one.

It might even deliberately leave messages in the queue: accumulating low-priority requests during the day, for example, to process them as a batch job at night, [when compute is cheaper](Azure-Implement-Native#azure-batch-processing).

The message queue will normally have more entries, for a longer period of time, in pull delivery than in push.

[Service Bus](Azure-Integration-ServiceBus) and [Queue Storage](Azure-StorageTypes-Queues) are Pull services. (Don't be too quick to use Queue Storage for integration!)

## You Can Use Both
A service isn't limited to subscribing by push delivery or by pull delivery, and will normally subscribe to some events as pull and others as push. "The system is going down for reboot in 30 seconds" requires a very different kind of response from "there's another record to be processed in a batch job tonight."