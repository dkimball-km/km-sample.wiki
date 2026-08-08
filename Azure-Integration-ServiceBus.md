# Service Bus
The Azure Service Bus is a [pull-notification](Azure-Integration-PushPull#pull-only) [PaaS](CloudPhilosophy-TypesAndEstates#paas) [message broker](Azure-Integration-PubSub#publisher-subscriber-broker-topic), using the [Publish-Subscribe, or Pub-Sub, design pattern](Azure-Integration-PubSub). Like all message brokers, it receives messages from one service (whether your own [microservice](Azure-Implement-Architectures-Microservices) or an Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) service) and transmits them to one or more other services (again whether your own or Azure's).

The Service Bus is unique for allowing large, structured messages to be exchanged directly, and transmitted in a queue. [All other options](Azure-Integration#achieving-integration) either require shorter, smaller messages; or require the [Queue-Blob pattern](Azure-StorageTypes-Queues#Message-Size-and-Structure) for sending large amounts of information; or don't use queues, and send [push notifications](Azure-Integration-PushPull#push-delivery). The Service Bus is also the most feature-rich of Azure's pull-notification brokers, as described below.

Because of this, the Service Bus is intermediate between a [push-notification](Azure-Integration-PushPull#push-delivery) internal-communications tool like [Event Grid](Azure-Integration-EventGrid), and a lightweight [pull-notification](Azure-Integration-PushPull#pull-only) tool like [Storage Queues](Azure-StorageTypes-Queues). It's best used to send large, discrete requests among services that have little in common.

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