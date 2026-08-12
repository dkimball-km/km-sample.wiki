# Webhooks
Webhooks are [a standard part of programming on the Internet](https://en.wikipedia.org/wiki/Webhook), supported as part of the Azure cloud.

The AZ-900 treats Webhooks as [an integration tool](Azure-Integration#achieving-integration), but they're both more and less than that. They're not a turn-key, [PaaS](CloudPhilosophy-TypesAndEstates#PaaS) integration solution. But they're a key part of all integration solutions under the hood, and they allow you to build your own integration as well.

## What Are Webhooks?
Webhooks are rules that when something happens, you send an HTTP message to a specified recipient.

As such, they can communicate effortlessly across [cloud estate](CloudPhilosophy-TypesAndEstates#cloud-estates) boundaries, talking to anything that can speak HTTP: any Internet-connected software on the planet.

## Use Cases
### [SaaS](CloudPhilosophy-TypesAndEstates#SaaS) Integration
Webhooks are a common, lightweight way of integrating with [SaaS](CloudPhilosophy-TypesAndEstates#SaaS) tools like Salesforce and ServiceNow -- or Github, Slack, Discord, Jira, Zendesk, or Stripe.

Only Webhooks can integrate with all [SaaS](CloudPhilosophy-TypesAndEstates#SaaS) tools, including ones not written by Microsoft. They can even act as a bridge between an external SaaS system and [other integration solutions](Azure-Integration#achieving-integration).

### Intra-Estate Communications
Webhooks are a good way for two microservices within your estate to talk to each other, and for a single microservice to send events to itself.

### DevOps
DevOps requires implementing and monitoring custom tasks, and communicating across estate boundaries. Webhooks are a vital part of that work, even as larger, more complex tasks might be implemented in [Logic Apps](Azure-Integration-LogicApps) instead.

### Implementing Azure in Azure
Like [Event Grid](Azure-Integration-EventGrid), Webhooks are part of how Azure implements itself in itself. But they have a much more foundational role. Without Webhooks, there could be no [Event Grid](Azure-Integration-EventGrid), none of the other [integration tools](Azure-Integration#achieving-integration), and very few of the other services that Azure provides.

## When Not to Use
Direct use of webhooks should be limited to small, lightweight communications, without auditing or compliance requirements, where it's easy to see if the task has succeeded or failed, and where retrying the task is low-friction.

Webhooks will tend to be involved in your implementation of your cloud estate, its presenting a UI to its users, and in simpler, more lightweight sorts of automation. But they won't be involved receiving and processing business data -- except to the extent that they're used under the hood in [other integration options](Azure-Integration#achieving-integration).

Webhooks don't offer routing, and don't provide retries if communication fails. They can't do queues or streams; they have no FIFO guarantees, or logging, or dead-letter queues. If you need any of these behaviors, you should look at other [integration tools](Azure-Integration#achieving-integration) instead.