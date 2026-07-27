# Azure SQL
SQL is the industry-standard database model, and has been so since the 1990s, when CPUs and hard disks caught up with its demands.

Like all [relational databases](https://en.wikipedia.org/wiki/Relational_database), SQL databases store their information in tables, which consist of columns and rows. The database system then queries these tables, both to look up individual records, and to build composite records by correlating tables with each other.

All databases have to do these tasks; SQL was designed from the ground up to make them easy to perform, while also making it easy and natural to have a single source of truth for every piece of information, a single "place" in the database where it lives. Pre-SQL databases could have contradictions in their data, making it unclear which records were actually true.

# Implementations and Tradeoffs
Azure provides a native SQL implementation, Azure SQL. But -- recognizing that no two SQL implementations are alike, and wanting to minimize the effort involved in moving an established system into the Azure cloud -- it also supports Microsoft SQL Server on virtual machines, and allows you to run any other SQL implementation on virtual machines as well.

The choice among Azure SQL, Microsoft SQL Server on VMs, and other SQL servers on VMs, is similar to the choice among [Azure App Services](Azure-Implement-Native#Azure-Implement-Native#azure-web-apps-app-services), [Containers](Azure-Implement-Native-Containers), and [Virtual Machines](Azure-Implement-VMs).

Azure SQL gives you the fewest headaches -- handling backups, patching, scaling, and [high availability](CloudPhilosophy-Benefits-HighAvailabilityAndScalability#high-availability) behind the scenes -- in exchange for the least flexibility. Hosting your own SQL gives you the most flexibility, but also the most management overhead. SQL Server on VMs is a middle ground.

But databases rarely need as much customization as applications do. A greenfield system will almost always be able to use Azure SQL, and a system [lift-and-shifted](Azure-Implement-LiftShift) into Azure should try to modernize its way into Azure SQL over time.

# Usage Scenarios
When individual records are meaningful, but aggregates of records are meaningless -- when storing configuration files, logs, and the like in a database -- you're better off with [Azure Table Storage](Azure-StorageTypes-Databases-ATS).

When you need extremely high performance, especially at a global scale, with many users reading and writing at once, use [CosmosDB](Azure-StorageTypes-Databases-CosmosDB). But don't adopt CosmosDB too quickly; it's designed for AI-LLM deployments, live-service games, [IoT](Azure-IoT) factory automation, and other extremely-high-performance tasks, and priced to match.

Pure SQL handles variable-length text poorly, by assigning fixed-width fields, and likewise can't really handle binaries with varying sizes. But there's a simple solution for this problem: add [JSON](https://en.wikipedia.org/wiki/JSON) columns to represent the variable-length elements, and keep the rest of the database in SQL. This is outside the scope of the AZ-900.

Whether incorporating JSON extensions or not, most tasks, in most databases, can get clean data, good performance, and efficient queries by sticking to SQL.