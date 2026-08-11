# Logic Apps
Azure Logic Apps are a [PaaS](CloudPhilosophy-TypesAndEstates#paas), flowchart-based, UML-like [visual programming language](https://en.wikipedia.org/wiki/Visual_programming_language). The AZ-900 presents them as an integration tool, but they're also a [compute](Azure-Implement-Compute) solution, implemented on top of Azure's [native compute](Azure-Implement-Native).

Understood as an integration tool, they can respond to both [Push](Azure-Integration-PushPull#push-delivery) and [Pull](Azure-Integration-PushPull#pull-delivery) communications. But they aren't a [message broker](Azure-Integration-PubSub#publisher-subscriber-broker-topic).

If you have complex interactions among your services, things that the [Service Bus](Azure-Integration-ServiceBus), [Event Grid](Azure-Integration-EventGrid), and [Event Hub](Azure-Integration-EventHub) can't express, Logic Apps are an excellent way to implement them.

## Use Cases
The following is not a complete list, but should give a sense of Logic Apps' niche.

### Complex Business Logic
Use Logic Apps to express rules that are heavy on business logic, simple to program, too complex to express in Service Bus or Event Hub, likely to cross microservice boundaries, and important to make visible and discoverable.

For example:
* When a PDF is uploaded to blob storage for Expense Reimbursement, email everyone in the expense-management mailing list
* When an account for a new customer is created, create a support ticket to assign them a sales representative
* When a request for a building inspector arrives, if it doesn't have a date and time, create a support ticket to clear it up; otherwise, add it to the Pending Inspections table

### SaaS Integration
Many SaaS systems are very complete in themselves, and have limited ability to connect to outside systems. If you need to move information from Salesforce or ServiceNow into your cloud estate, or if you want to update Teams or Slack as your state of affairs changes, you'll need a Logic App to do it.

### DevOps automation
DevOps' life can be made easier with simple rules like:
* When a Github issue is created, create an announcement on Teams
* When a change goes into production, save the logs to Blob Storage

### Humans in the Loop
Many tasks require human judgment. Should this request be approved or not? When should this ticket be escalated? Logic Apps can easily be set up to send e-mails and notifications.

## Under the Hood
Being a programming language in its own right, the internals of Logic Apps are very complex, and far outside the scope of the AZ-900.

Logic Apps will not [intentionally drop your messages](Azure-Integration-EventGrid#stream-pull-mode) -- but they're implemented over HTTP, often using [Webhooks](Azure-Integration-Webhooks). If an HTTP connection isn't available at a given time, a Logic App trigger will fail, and won't retry. Logic Apps' communications are are not as durable as the message brokering provided by [Service Bus](Azure-Integration-ServiceBus) and the main Push mode of [Event Grid](Azure-Integration-EventGrid).

Logic Apps also don't have the [Service Bus](Azure-Integration-ServiceBus)' robust logging. Nor do they have the low latency of the [Event Grid](Azure-Integration-EventGrid) and [Event Hub](Azure-Integration-EventHub).