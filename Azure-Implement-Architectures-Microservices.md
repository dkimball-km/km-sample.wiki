# Microservices
Microservices divide your application into several independent pieces, which communicate with each other by sending messages to each other's APIs and receiving responses in turn.

## How Large is a Microservice?
Bigger than you'd think from the name. The recommended size for a microservice is four to ten full-time developers, plus supporting staff.

A website might be split into three microservices: Front End, Back End, and Storage.

## Advantages of Microservices
### Statelessness
Microservices are structurally well-suited to [statelessness](Azure-Implement-Architectures-Stateless). If your system is already passing messages from one microservice to another, it's more natural to also receive state as a similar sort of message, and to send back changes to state as a message in turn.

### Containerization
Each individual microservice can be run in a [container](Azure-Implement-Native-Containers), whether in a dedicated [Azure Container App](Azure-Implement-Native-Containers#azure-container-apps-aca) or as part of a [Kubernetes](Azure-Implement-Native-Containers#azure-kubernetes-services-aks) deployment.

When one part of the application starts facing heavy load, new instances of its containerized microservice can be deployed, without needing to deploy more copies of the other microservices that aren't presently under load.

Similarly, when a part of the application has little to do, instances of its microservice can be removed, while the rest of the application might remain busy.

### Administration and Release Cycles
When microservices are in use, each team in the company can release software updates -- to its own microservice -- on its own schedule. If the Back-End team has fully tested a change to their software, bringing it through code review, QA, and UAT, while the Storage team is struggling, Back-End can carry out its release without waiting for Storage.

This administrative benefit was the original reason microservices were developed, and it remains a very important advantage, especially in large organizations. But microservices turned out to offer substantial software benefits as well.

## Microservices and Azure
Azure's [containerized](Azure-Implement-Native-Containers) compute options, [Azure Container App](Azure-Implement-Native-Containers#azure-container-apps-aca) and [Kubernetes](Azure-Implement-Native-Containers#azure-kubernetes-services-aks), are designed for microservice-based software architecture. Each microservice runs in its own containers, scaling independently, and can be deployed without affecting others.

## Stylistic Note
This wiki will routinely refer to "Azure services and your microservices," or to "your microservices" in general.

This isn't meant to disparage the code you create, or to imply that they're lesser than what Azure offers. Without your microservices, your business wouldn't be able to function!

But it is meant as a nudge. When designing a greenfield cloud estate, you should design it as microservices. When you're modernizing existing code, factoring it out into microservices should be an early priority.