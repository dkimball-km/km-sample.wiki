# CosmosDB
CosmosDB is a multi-model database, supporting four distinct kinds of data, four "data models":
* [SQL](Azure-StorageTypes-Databases-SQL)-like records
* [Table Storage](Azure-StorageTypes-Databases-ATS)-like key-value pairs
* [Blob Storage](Azure-StorageTypes-Blobs)-like documents
* [Graph Data](https://en.wikipedia.org/wiki/Graph_database), which doesn't have an analogy elsewhere in Azure's storage model.

It also provides many ways of extracting this data, including SQL queries and integration with third-party databases.

CosmosDB was designed to handle situations where SQL databases struggled: where large quantities of mixed data had to be delivered at high speed. Think of it as halfway between [SQL](Azure-StorageTypes-Databases-SQL) and [Blob Storage](Azure-StorageTypes-Blobs), and you won't be too far off.

It's globally distributed, across all Azure [Regions](Azure-PhysicalImplementation), by default. This is similar to how [Front Door](Azure-Networking-Performance-FrontDoor) caches data for consumers to read -- except that CosmosDB is also responsible for writes.

Application instances running in a given Region will write to, and read from, their local instance of a CosmosDB database. The local instance then passes its data along to other instances. Performance versus speed can be fine-tuned, choosing [strong consistency](https://en.wikipedia.org/wiki/Strong_consistency), [eventual consistency](https://en.wikipedia.org/wiki/Eventual_consistency), or anything in between; weaker consistency guarantees mean higher performance.

CosmosDB also provides automatic scaling, in a way that resembles a [VM Scale Set](Azure-Implement-VMs-Deployment#vm-scale-sets) or a [Container App](Azure-Implement-Native-Containers#azure-container-apps-aca). You don't normally think of a database as needing automatic scaling, but that's the kind of task that CosmosDB was designed to handle.

# Use Cases
AI/LLM support. CosmosDB is used to support both Microsoft's Copilot and OpenAI's ChatGPT. The language models themselves aren't stored in CosmosDB, but it holds the supporting information that they need: metadata, session data, user context, embedded media, and the like.

[IoT tasks](Azure-IoT), which are more likely to be factory control than home automation. Here CosmosDB's [Load Balancer](Azure-Networking-Performance-LoadBalancer)-like behavior is particularly important.

Retail and marketing; e-commerce in general. Microsoft uses CosmosDB for Windows Store and Xbox Live; many other companies have also found CosmosDB useful for this task.

Live-service games need to handle large amounts of data, transmitting it among players in near-real-time. Here too, CosmosDB is very useful.

Highly elastic workloads -- concert bookings are the textbook example, even more than e-commerce or live-service games -- benefit from CosmosDB's automatic scaling.

# When to Avoid
CosmosDB is built for world-scale deployments with large amounts of data and many users -- and is priced to match. A startup doing a greenfield deployment is wildly unlikely to need it. All organizations should think carefully about whether it's necessary or overkill -- not just for the organization as a whole, but also for each particular task. A [cloud estate](CloudPhilosophy-TypesAndEstates#cloud-estates) large and complex enough to need CosmosDB, will probably use a wide variety of databases.

The sort of tasks that could have been handled with a card index once upon a time -- like accounting, inventory management, or CRMs (Customer Relations Management, like Salesforce) -- will find CosmosDB's extra features unnecessary and its price inefficiently high. They're better off sticking to SQL.

If you have variable-length text or variable-sized files in your database, but you don't need high performance and autoscaling and the rest (medical databases are the classic case of this), then pure SQL is too rigid and CosmosDB is overbuilt (and priced to match!). Stick to SQL, but add JSON columns -- which are outside the scope of the AZ-900.

Scientific and analytical workloads (called OLAP, Online Analytical Processing) are better off with Microsoft Fabric, which is outside the scope of the AZ-900.