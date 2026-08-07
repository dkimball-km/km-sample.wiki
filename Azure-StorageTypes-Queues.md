# Azure Queue Storage
Azure Queue Storage (also just called Queues for brevity) is a messaging store, using standard, first-in-first-out (FIFO) [queues](https://en.wikipedia.org/wiki/Queue_(abstract_data_type)).

You can have multiple Queue Storage queues in the same cloud estate, and larger estates probably will.

# Not Fully FIFO
This is worth saying early, and calling attention to, because it's surprising given what Queue Storage is:

Queue Storage is not truly FIFO.

It does its best to enforce FIFO, and normally it succeeds. But under heavy enough load, dealing with a large enough volume of messages, messages might be processed out of order.

If this isn't acceptable for your use case, use the [Service Bus](Azure-Integration-ServiceBus), which has a firm FIFO guarantee.

# Two Kinds of Queue
Azure offers two kinds of queue.

Queue Storage, discussed here, provides simple, lightweight messaging, making it easy for components of a cloud estate to communicate.

[Service Bus queues](Azure-Integration-ServiceBus) provide transactions, robust logging, pub/sub (publish/subscribe) patterns, a dead-letter queue, and a firmer FIFO guarantee, making them much more robust.

Use Queue Storage when your messages are transient; when they don't need long-term retention. (Or combine Queue Storage with backups when you have huge numbers of messages to be processed.)

Use the Service Bus when the messages matter, and might need to be retained.

# Use Cases
Task scheduling and background processing. A Web app receiving a request that triggers something slow (like resizing an image or generating a PDF) doesn't have to do it synchronously; it can use a storage queue to tell the back-end to carry out this task. A Function wakes up and does the processing, and uses the same queue to tell the front-end when it's done.

Decoupling. A front-end has a request; a back-end receives and processes it; and the request itself isn't something that needs to be archived.

Dealing with unreliability. If a connection is unreliable, or if your system is one that tends to produce "transient errors" that go away on their own (most don't!), Queue Storage's [automatic retries](Azure-StorageTypes-Queues#Quality-Control) will keep the request going until it's properly received and acknowledged.

Communicating with external systems, especially with [IoT](Azure-IoT) devices and legacy programs.

[Queue-Blob](Azure-StorageTypes-Queues#Message-Size-and-Structure) workflows, which are particularly good when your workflow involves users sending substantial files (like scanned legal forms).

Anything with low complexity, high volume, and limited need for long-term retention. Queue Storage can handle millions of messages cheaply.

# When Not to Use
Use the [Service Bus](Azure-Integration-ServiceBus) instead of Queue Storage when you need:
* One-to-Many messaging -- the ability to send a message from one source to many recipients
* Transactions
* Duplicate detection
* [Dead-letter queues](Azure-StorageTypes-Queues#What-Is-a-Dead-Letter-Queue?)
* A firm FIFO guarantee. Queue Storage is not fully FIFO when under heavy enough load; when dealing with large enough volumes of messages.

# Sending Messages
Queues allow parts of your cloud estate to send messages to each other. And this includes parts of the estate that aren't running in the Azure cloud!

Queues are accessed through HTTPS calls, so anything that can see the queue's [endpoint](Azure-Networking-Endpoints) can see the queue.

# Message Size and Structure
A queue (and most cloud estates will have several) can hold millions of messages, but each message is limited to 64 KB in size. Messages are normally structured as a "Queue-Blob pattern," where the queue message contains control information and a pointer to a file in blob storage, which contains the message's payload.

# Quality Control
## Logging
All messages that pass through a queue are logged. This allows them to be replayed, rolled back, and audited.

## Retrying Messages
When the recipient fails to read a message, it's added back to the queue.

## Poison Queues
A message that repeatedly fails can be moved to a "poison queue" for manual inspection.

### What is a Poison Queue?
A poison queue holds messages that have failed rules you've programmed, pulling them out of the main queue. These are typically messages that failed repeatedly.

Poison queues aren't a built-in feature of Queue Storage; your organization must create them itself if it wants them.

### What is a Dead-Letter Queue?
A dead-letter queue, like the one the [Service Bus](Azure-Integration-ServiceBus) provides as a turnkey service (so that your developers won't need to work on it), holds messages that repeatedly failed, but also ones that were malformed or that violated other queue policies.

And which policies are those? Azure provides a variety of rules that you can toggle on or off, and you can write your own as well. But this is getting far beyond the scope of the AZ-900.

# Queues and Functions
Queues pair very well with [Azure Functions](Azure-Implement-Native-Functions#functions), to build an [event-driven architecture](Azure-Implement-Native-Functions#event-driven-architectures) in some part of your cloud estate.

# Tiers
Unlike blob and file storage, Azure Queue Storage doesn't have tiers.