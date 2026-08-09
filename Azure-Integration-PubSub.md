# Pub-Sub
All Azure Integration options -- the [Service Bus](Azure-Integration-ServiceBus), [Event Grid](Azure-Integration-EventGrid), [Event Hub](Azure-Integration-EventHub), [Logic Apps](Azure-Integration-LogicApps), [Webhooks](Azure-Integration-Webhooks), and [Queue Storage](Azure-StorageTypes-Queues) -- use variations of the Publish-Subscribe, or Pub-Sub, design pattern. Some of these variants are a bit more variant than others, of course.

## Publisher, Subscriber, Broker, Topic
In Pub-Sub, a service declares to the message broker -- whether the [Service Bus](Azure-Integration-ServiceBus) or the [Event Hub](Azure-Integration-EventHub) or anything else -- that it intends to publish messages of a certain sort. This new category of messages is called a "Topic." The broker records that this topic now exists. This is "Publishing," and the service is now called the publisher.

Then, any number of services may tell the broker that they'd like to be informed when messages about this topic appear. This is "Subscribing," and these services are now called subscribers.

A service can be both a publisher and a subscriber, publishing messages on one topic while subscribing to messages on other topics; and most services -- especially your [microservices](Azure-Implement-Architectures-Microservices) -- will be both. Any number of services can also subscribe to any particular topic.

## Push or Pull is Fixed
This is discussed in detail in the [Push and Pull Messaging article](Azure-Integration-PushPull#push-or-pull-is-fixed-sort-of).

## Under the Hood
### Push
A Push broker simply sends a message to all subscribers, whenever a new message is generated in a topic. This message is most often HTTP, but might be MQTT, an [IoT](Azure-IOT)-related format that's out of scope for the AZ-900.

### Pull
A Pull broker uses a more complex process than a Push broker would use.

First, the broker creates one message queue for each pair of publishing and subscribing services.

Then, whenever a message of a published type is generated, a copy of it goes into each of those message queues.

Each subscriber sees that the message has arrived, and processes it at the pace it deems best, not affected by how other subscribers process it. It could be that one subscriber to a topic processes the message as soon as it sees it; that another has other messages or other tasks that have higher priority; and that a third waits for the evening, to process them all at once [when compute is cheap](Azure-Implement-Native#Azure-Batch-Processing).

And different subscribers can process a message in very different ways.

### Event Hub
There's Push, there's Pull, and there's Event Hub. Unlike Azure's other brokers, Event Hub uses many-to-one messaging, with a single subscriber for a huge number of publishers. Technically it's a form of Pull broker, but starting from the assumption that it's a conventional Pull broker will lead you astray. See the [Event Hub](Azure-Integration-EventHub) article for details.