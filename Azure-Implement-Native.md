# Native Azure Compute
Native Azure compute, as distinct from [Azure-native virtual machines](Azure-Implement-VMs) and [VMWare virtual machines](Azure-Implement-AVS), fall into four categories.

All four offer advantages in performance, ease of use, and/or cost, compared to virtual machines. Or at least, they offer these advantages when doing ordinary processing tasks. If you need a task involving graphics cards -- whether scientific computing or graphics rendering or AI training or various others -- VMs are the only suitable choice. And you must choose an operating system and drivers from one of the menus that Azure provides. If you need a different OS or custom drivers, you'll need a VM to run them on.

The Native Compute options are:

## [Containers](Azure-Implement-Native-Containers)
The most heavyweight of the four native compute options, the least different from VMs. Complex, but powerful and flexible, these are discussed in [their own article](Azure-Implement-Native-Containers).

## [Functions](Azure-Implement-Native-Functions)
Functions are event-driven. They spend most of their time asleep, consuming none of your compute budget. When work arrives, they process it, return the results, and go back to sleep.

Functions can't be the whole of a solution, but they can be more of it than you might expect; interactions with the Web are particularly well-suited for event-driven architectures. A greenfield project can benefit from putting a lot of processing in Functions, and they make a promising target when refactoring.

Functions are important to understand, especially for the AZ-900 exam; and they're quite different from most non-cloud compute. Like containers, they have [their own article](Azure-Implement-Native-Functions).

## Azure Web Apps (App Services)
Azure App Services or Web Apps are a [PaaS](CloudPhilosophy-TypesAndEstates#paas) tool for quickly deploying simple Web apps. If you have an idea for a startup, App Services can get you from idea to implementation quickly. You'll probably outgrow App Services over time, but you won't run out of runway while you're still standing up your initial offering.

Microsoft was once infamous for favoring its own technologies over everyone else's, but those days are over. When building an App Services app, you can use any industry-standard technologies. You can host the app in virtualized Linux, deploy automatically from Git, and use whatever language you like: certainly ASP.NET, but also Java, Ruby, Node.js, Python, or even PHP.

### Mobile Apps
A sub-offering of Web Apps, Mobile Apps are an easy-to-build back end for iOS or Android apps. A few clicks will give you [a cloud-based SQL database](Azure-StorageTypes-Databases-SQL), authentication against common sources of [federated identities](Azure-IAS-IdentityTools-EntraExternalIDs) (Microsoft authentication, Google, X, Facebook), push notifications, and a way to run custom back-end logic in C# or Node.js. This lets you start writing your differentiators, your business logic, as quickly as possible. To create that business logic, Azure provides SDKs for native iOS, native Android, Xamarin, and React Native.

## Azure Batch Processing
A native way to run batch jobs, lightweight and easy on compute consumption. These are normally run on [spot VMs](CloudPhilosophy-ConsumptionBasedPricing#spot-vms), mentioned earlier in the question of [Consumption-Based Pricing](CloudPhilosophy-ConsumptionBasedPricing).

When you set them up, you'll need to break your batch jobs into chunks and checkpoint them, so that work can be saved as the spot VM runs.

Batch jobs in Azure Batch Processing can be parallelized across multiple nodes, making them efficient for large workloads. (Remember that each task in a batch job must be independent of all others, so that the batch records can be processed in any order. When processing is complete, you'll go back to linear, or at least more-linear, logic.)

# [Azure Logic Apps](Azure-Integration-LogicApps)
Azure Logic Apps are a part of [integration](Azure-Integration), and are discussed [in their own article](Azure-Integration-LogicApps), but are worth remembering here. Once you have [microservices](Azure-Implement-Architectures-Microservices), Logic Apps are one of the ways of connecting them.