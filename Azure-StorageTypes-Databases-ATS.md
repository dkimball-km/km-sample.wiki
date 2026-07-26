# Azure Table Storage (ATS)
Azure Table Storage is a [NoSQL](https://en.wikipedia.org/wiki/NoSQL) store for large numbers of key-value pairs. It's the simplest, most lightweight database model that the Azure cloud offers.

# Pros and Cons
Individual reads and writes, and lookups of individual records, are very fast. Azure Table Storage is cheap in terms of cost as well as performance, and can hold immense amounts of data.

But drawing conclusions about the data in this database, or running reports on its contents, or correlating and cross-referencing entries in multiple tables -- the sort of tasks that [SQL](Azure-StorageTypes-Databases-SQL) excels at -- will be slow, complex, and inefficient.

And it can't hold the large files or other complex items that [Blobs](Azure-StorageTypes-Blobs) and [CosmosDB](Azure-StorageTypes-Databases-CosmosDB) can.

# Use Cases
Use Azure Table Storage when the individual records are meaningful, but the aggregate of the records is meaningless. This means configuration files and related concepts.

The most common real-world use cases are:
* Configuration files. Instead of a [fileshare](Azure-StorageTypes-Files), you can give your configuration files a structure that Azure understands and enforces, while making them easy to read and change.
* User preferences, and the simplest sorts of profile data: last login time, days until password expires, and the like.
* The device registry for an [IoT](Azure-IoT) system. The actual telemetry should pass through the [Event Hub](Azure-Integration-EventHub) and be stored in [CosmosDB](Azure-StorageTypes-Databases-CosmosDB).
* Simple logs, like audit trails, append-only logs of routine operations, markers of whether a job ran and if so when. The sort of logs that are routinely deleted, and that will only be viewed when something goes badly wrong.
* Supporting information for the Queue-Blob pattern, supporting [Azure Queue Storage](Azure-StorageTypes-Queues) and [Blob Storage](Azure-StorageTypes-Blobs).

# When to Avoid
Table Storage is the best of all databases in its niche, but it exists only for that niche; it's not meant for general-purpose use. As a rule, if business data is being stored in Table Storage, something has probably gone wrong. It's not guaranteed, but it's likelier than not.

There are whole families of tasks you shouldn't try to use Queue Storage for:
## Joins (Cross-Table Correlations)
SQL databases can gracefully correlate users with orders, products with categories, measurements with the devices that took them. Table Storage can't. Technically it can, eventually, but only by writing your own implementation of SQL around it; and that sort of work is what the cloud is designed to avoid.

## Complex Schemas
If records can be related to each other, if fields can only contain certain ranges of data, if there are multiple types of entity involved, if your schema changes: then modeling this data in any database will be challenging, but using Table Storage will only make things harder.

Stick to [SQL](Azure-StorageTypes-Databases-SQL) or [CosmosDB](Azure-StorageTypes-Databases-CosmosDB), which will give you tools to at least partially manage and comprehend your data.

## Reporting, Analytics, Dashboards
Table Storage is good for holding specific pieces of information that have little to no interconnectedness. In a log, the only way in which two lines relate is that one came before the other; in a configuration file, two lines are only related because they help configure the same software. And when you need to correlate the contents of two configuration files, or of two logs, you'll rarely need to do more than look at them side by side.

When these constraints aren't true -- when you'll need to go deep into your data, summarizing to an observer what's going on -- you'll want to keep that data out of Table Storage.

## Large Documents and Binaries
These can be stored in [CosmosDB](Azure-StorageTypes-Databases-CosmosDB) and in [Blobs](Azure-StorageTypes-Blobs), but not -- or at least not at all conveniently or efficiently -- in Table Storage or [SQL](Azure-StorageTypes-Databases-SQL).