# Service Bus
The Azure Service Bus is a [PaaS](CloudPhilosophy-TypesAndEstates#paas) "message broker," which receives messages from one service (whether your own [microservice](Azure-Implement-Architectures-Microservices) or an Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) service) and transmits them to one or more other services (again whether your own or Azure's).

# Pub-Sub
The Service Bus uses the [Publish-Subscribe, or Pub-Sub, design pattern](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern).

A service declares to the Service Bus that there are certain messages that it will send out, and that these have such-and-such an encoding and will contain such-and-such metadata. This is "Publishing."

Then, one or more other services might declare to the Service Bus that they want to be informed when these messages are created. This is "Subscribing."

The Service Bus sets up one message queue for each pair of publishing and subscribing services. When a message of a published type is generated, a copy of it goes into each of those message queues. Each subscriber sees that the message has arrived, processes it -- at its own pace, not waiting for other subscribers -- and removes the message from the queue when it's done processing it. The subscriber then goes back into a waiting state, or does other things, until the next message arrives.

A service can be both a publisher and a subscriber, and most services -- especially your [microservice](Azure-Implement-Architectures-Microservices) -- will be both.

# Other Useful Features
The Service Bus allows [transactions](https://en.wikipedia.org/wiki/Transaction_processing), allowing you to group multiple messages into one operation, so that either they'll all be processed and carried out, or else they'll all be rolled back.

(The classic use of transactions is in e-commerce. When a customer makes a purchase, you want to charge their credit card, record the purchase, deduct the item from your inventory, and order the item shipped out. If any of these things can't be done -- if the card is declined or the item's not in stock or something's wrong with your shipping or bookkeeping -- you want to cancel all of these actions at once, rather than doing some but not others.)

The Service Bus includes a [dead letter queue](https://en.wikipedia.org/wiki/Dead_letter_queue) where messages rejected by a subscriber are stored, to be inspected by humans to find out why they were rejected.

It offers a firmer FIFO guarantee than [Queue Storage](Azure-StorageTypes-Queues) does; messages are much more likely to be seen and processed in the order in which they arrive. This guarantee still isn't absolute, though, unless sessions are used -- and sessions are outside the scope of the AZ-900.

By default, the Service Bus discards messages once they've been fully processed, but it can be configured to archive them.

# Not the Enterprise Service Bus (ESB)
The Azure Service Bus is not to be confused with the old pattern of the [Enterprise Service Bus (ESB)](https://en.wikipedia.org/wiki/Enterprise_service_bus), which turned out to actively encourage turf warring between teams, and has long since fallen out of favor.

The ESB made every service in the estate aware of every message, and made each service evaluate each message as it came in, deciding whether or not to process it, and saving the message if it needed to be processed. This was the part of the ESB that encouraged inter-team turf wars: every format implemented anywhere in the organization, now had to be understood everywhere in the organization. That meant a great deal of development and QA overhead.

The Azure Service Bus is much more lightweight. It's an opt-in system that can be ignored entirely, where a given [microservice](Azure-Implement-Architectures-Microservices) only has to understand the formats of the messages it cares about.

# Service Bus and [Queue Storage](Azure-StorageTypes-Queues)
The tradeoff between the Service Bus and [Queue Storage](Azure-StorageTypes-Queues) is the tradeoff between reliability and performance. The Service Bus offers much more robust message handling, and is better for messaging that acts as an integral part of your estate. But [Queue Storage](Azure-StorageTypes-Queues) can handle many more messages at a time, and it can handle them much more cheaply.

Most cloud estates use the Service Bus for internal messaging, and [Queue Storage](Azure-StorageTypes-Queues) for handling user requests coming in over HTTP.