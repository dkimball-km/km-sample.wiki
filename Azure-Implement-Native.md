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
A [PaaS](CloudPhilosophy-TypesAndEstates#paas) tool for quickly deploying simple Web apps. If you have an idea for a startup, App Services can get you from idea to implementation quickly. You'll probably outgrow App Services over time, but you won't go out of business standing up your initial offering.

## Azure Batch Processing
A native way to run batch jobs, lightweight and easy on compute consumption. These are normally run on [spot VMs](CloudPhilosophy-ConsumptionBasedPricing#spot-vms), mentioned earlier in the question of [Consumption-Based Pricing].

When you set them up, you'll need to break your batch jobs into chunks and checkpoint them, so that work can be saved as the spot VM runs.

Batch jobs in Azure Batch Processing can be parallelized across multiple nodes, making them efficient for large workloads. (Remember that each task in a batch job must be independent of all others, so that the batch records can be processed in any order. When processing is complete, you'll go back to linear, or at least more-linear, logic.)

# Azure Logic Apps
These are a recent feature, using workflow automation tools to integrate your apps, data, and services through pre-built connectors. They act as a plug-and-play architecture for your existing [microservices](Azure-Implement-Architectures-Microservices).

Azure Logic Apps aren't a compute option, but they let you use your compute much more efficiently. As such, they're worth mentioning here.