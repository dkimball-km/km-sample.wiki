# Databases
Databases provide structured storage, which might be as simple as "everything is a key with a value" or might be much more complex. All forms of database trade flexibility for performance, limiting what can be written into them, but looking it up quickly. When you want one particular record out of a large number of them, a database is a faster, more efficient way to get this record than searching through a file -- whether in a [fileshare](Azure-StorageType-Files) or in [blob storage](Azure-StorageTypes-Blobs) -- would be.

Azure provides many kinds of databases, but the AZ-900 focuses on three kinds, which between them can handle most situations. Arranged from simplest to most complex, these are:

## [Azure Table Storage](Azure-StorageTypes-Databases-TableStorage)
A lightweight NoSQL store, holding large numbers of key-value pairs. Not suitable for complex, structured data, but cheap and responsive. Often used to hold configuration data.

## [SQL](Azure-StorageTypes-Databases-SQL)
SQL is a well-established, standard model of database, very good for holding structured, production-quality data. It has well-known pitfalls, but just about every system knows how to work with it.

Azure offers both a dedicated Azure SQL, and native support for SQL implementations by other vendors.

Azure also allows SQL databases to be either fully managed (in the Azure cloud, as Azure SQL) or self-hosted (running SQL Server on a VM; but Azure remains aware that this is an SQL database). Self-hosted gives you more flexible configurations, in exchange for a bit less efficiency, and more configuration options that could go wrong.

## [CosmosDB](Azure-StorageTypes-Databases-CosmosDB)
A deluxe database that supports many data models ("multi-model"), and which is globally distributed by default. It supports many ways of querying and extracting data (including SQL queries), and can be tuned between consistency and performance depending on the nature of your workload.

When your data is larger or more complex than what SQL can handle -- especially when you have large quantities of text, of unpredictable length, in your database -- CosmosDB is the right choice; likewise when its tuneable behaviors, or its many ways of querying, are necessary. But when your data is straightforward enough that SQL can handle it, you're generally better off with SQL.