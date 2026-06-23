# How to Implement an Application in Azure
If you want to use the Azure cloud, you'll need to create an application in it. What will that look like? What will you need?

## Storage
You'll need somewhere for your application to put its data; that is to say, you'll need storage. This is covered in its own section, [Azure Storage](Azure-Storage).

## Compute
But you'll also need the application itself, a way to do things with your data. You'll need what Azure calls [compute resources](Azure-Implement-Compute).

### Writing from Scratch
If you're writing an application from scratch, a greenfield application, there are certain [recommended architectures](Azure-Implement-Architectures) that will make your life easier in the cloud: [statelessness](Azure-Implement-Architectures-Stateless) and [microservices](Azure-Implement-Architectures-Microservices).

Statelessness makes an application easier to scale, parallelize, and heal. Microservices keep an application from becoming a tightly-interwoven monolith, and so make statelessness easier to create and maintain. Both of these help to achieve [high availability and scalability](CloudPhilosophy-Benefits-HighAvailabilityAndScalability).

### Converting an Existing Application
If you're converting an existing application, the usual path is to begin with [Lift-and-Shift](Azure-Implement-LiftShift), taking your existing VM-based architecture and moving it from your own data centers to an [IaaS](CloudPhilosophy-TypesAndEstates#iaas) deployment in the Azure Cloud.

After a successful lift-and-shift, many organizations will move on to refactoring and replatforming, converting their application into something cloud-native, replacing VMs with cloud-native compute resouces.

### Once in the Cloud
Once you're in the cloud, whether because you're writing a new application, or after a successful Lift-and-Shift, you can begin to use [native Azure compute options](Azure-Implement-Native).

These resources let you run applications more efficiently. You'll enjoy both higher performance, since scalability becomes easier, and lower cost, since Azure-native compute resources have lower processing overhead than VMs.