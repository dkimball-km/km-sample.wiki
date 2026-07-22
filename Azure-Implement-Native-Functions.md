# Functions
## Overview
Where containers are a notch lower in footprint than VMs, Azure Functions are a notch lower than containers. But they get there by taking a different design philosophy.

Both a container and a VM are always on, always running, if only at a low level of resources used. (Recall how a [Burstable VM](Azure-Implement-VMs#b----burstable) will accumulate CPU credits in periods of low activity, then expend them in spikes.)

A container will typically have a shorter lifetime than a VM, and it will spend much less compute on its operating system and other non-business-logic overhead; but for as long as it's running, it's actively running.

A Function, though, is event-driven:
* It wakes up in response to an event.
* It processes the data it receives.
* It returns a response.
* And then, it goes back to sleep.

## Event-Driven Architectures
An event-driven architecture is one in which the program sleeps by default. (Like a gas stove, there's always a software pilot light burning, but it doesn't use much compute.) When it receives input, the program wakes up on response to it, processes the input, and returns a reply. Then it goes back to sleep.

If you've used a Web browser, used a conversational AI, or played a turn-based computer game, you've interacted with an event-driven architecture.

## Functions and Statelessness
Azure Functions default to being stateless, but there's an alternative available, Durable Functions.

The difference here is that a Durable Function receives a context object (and so will need rules to comprehend and respond to it), while a stateless Function does not. There are specific situations where a Durable Function is needed; they're good for order processing, for example, where the status of a particular order must be preserved across multiple steps. But the default sort of Function is the stateless kind.

# Functions are Serverless
Functions are an implementation of serverless computing, a design philosophy that entirely removes the server from the customer's domain of control. This means that:

The customer isn't responsible for hardware management or software updates, even at the level of deciding how much RAM to give a VM.

Scalability is very easy with serverless systems, and doesn't require configuration. A serverless-deployment website will never go down, under any level of load. (In theory. In practice, there are limits, but these limits are meant to be set as high as can be managed.)

And the OPEX bill can be surprisingly modest. You're paying as much money as it takes to handle periods of intense activity, but you're paying nothing at all in periods where no activity is occurring. (The function architecture still has its pilot light, but Azure gives you that pilot light for free.)

# Use Cases
When they can be be pulled off, Azure Functions are a very efficient solution.

They're particularly good when you have small tasks that are carried out at unpredictable times: in response to a REST request from the client side of a Web application; in response to a timer; in response to a message from another Azure service.

Functions pair perfectly with Web apps, as the back-end where a Web app is the front-end.

If you're writing a greenfield solution, there will almost certainly be parts of your system that are best implemented as Azure Functions. If you're refactoring an existing system, Functions are worth remembering as a potential refactoring target.

## Functions and Integration
Because they're an event-driven architecture -- because they wake up, respond to an event, and then go back to sleep -- Azure Functions are an excellent, efficient way of implementing behaviors for [integration](Azure-Integration).

# Function Triggers
Azure allows functions to wake up and run in response to the following triggers:
* HTTP trigger from a REST endpoint: wake up when an HTTP request is received.
* Timer trigger: run on a fixed schedule.
* Queue trigger: run when a message arrives.
* Blob trigger: run when a file is uploaded.
* Event Grid trigger: run when a relevant event occurs.
* Service Bus trigger: run when a message arrives, or another condition (that you set up) is triggered.

# A Sample Architecture
The classic ecology for a Web-focused "Serverless Microservices" architecture is:
* Web app for UI
* Functions for backend logic
* Azure Storage for storage and data persistence
* Event Grid for events
* Service Bus for messaging