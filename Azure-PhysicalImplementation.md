# Physical Layout of the Azure Cloud
The Azure cloud is divided into four layers:
* Geopolitical Region -- the US, Europe, etc.
* Region: East US, South Central US, West US, etc.
* Availability Zone: a network of data centers within a region
* Data Center: individual data center, part of an Availability Zone

This layout allows Azure Regions and Zones to behave differently in response to different regulations, and allows data to be colocated with its likely customers for lower latency. While it also gives the aggregate network a tremendous amount of geographic redundancy, and immense ability to isolate and route around faults.

## The Four Layers
### Geopolitical Regions
These have a very modest role in Azure software design or deployment, but they figure as an input to how Regions are designed. Political borders and different regulatory regimes have to be respected, but so do geographic constraints; it makes good sense to divide the US into East and West.

### Regions
A Region is made up of one or more Availability Zones. Sort of.

A Region might not have Availability Zones. In that case, the customer still doesn't have to worry about individual data centers, and the Region does its best to furnish uptime and reliability; but you can't architect for zone-level failover, and the Region is unlikely to be able to provide four nines of uptime. If you do need four nines, you're likely to need cloud services in multiple Regions, accepting higher latency.

Regions without AZs are typically poorer parts of the world, or parts where the Azure cloud's presence is still fledgling. But Microsoft wouldn't have expanded to the area at all if it couldn't count on having a market there, or if Azure couldn't provide a better deal -- more uptime, less expense -- than most organizations could hope for there from building private data centers.

Azure load balancing happens at the service level, apart from Traffic Manager and Front Door, which operate at the global level. Azure doesn't load balance across Availability Zones within a Region, unless the service is zone-redundant.

### Region Size
Regions can be anything from vast to surprisingly small; Italy North and Israel Central, for example, are Azure regions.

### Region Pairs
For further reliability and protection against outages, Azure has Region Pairs for many regions, like the East and West US, Southeast Asia and East Asia, and West and North Europe, providing redundancy between the two, for disaster recovery and continuous uptime.

These regions are far enough away from each other that they'll hopefully not be affected by the same disaster or civil war or power outage at the same time; while close enough together in all senses (including time zone) that they can take over from each other if necessary.

If two regions are paired and both go down, Microsoft will move heaven and earth to get at least one of the pair up quickly. Azure updates are likewise rolled out to one paired region and then the other, just in case the update creates any problems. And, wherever possible, the two regions share a regulatory regime.

There are a few regions that have unidirectional pairings; Brazil South is paired with South Central US, for example. And Italy North, Poland Central, and Israel Central don't have true region pairs, but rely on availability zones and distributed storage.

### Sovereign Regions
Azure also includes sovereign regions, which are separeate Azure clouds independent of the main one and of each other. US DOD Central, US Gov Virginia, and US Gov Arizona are sovereign regions, often independent of each other as well as of the wider Azure cloud. The Chinese Azure cloud -- China East, China North, and more -- is a sovereign region in aggregate, operated by a Chinese company, 21Vianet, through an agreement with Microsoft.

### Availability Zones
Availability Zones (AZs) are where a lot of the magic happens. Each availability zone is comprised of multiple data centers; if anything goes wrong at one of them, the AZ can fail over to another one. If a whole availability zone is somehow disconnected, others in the Region can take its place.

Not all Azure Regions have Availability Zones; when they do, there are always three.

While a customer contracting with Microsoft can't explicitly choose data centers, they can explicitly allocate work out among multiple availability zones -- putting the main body of VMs or other work in one zone, and replicating them to the other two or more. But there's an extra cost to this.

Not all Azure services support availability zones. When a service does, it falls into one of three categories:
* Zonal service: something that lives in a particular availability zone and must be duplicated to others: a VM, a managed disk, an IP address. NICs are also handled at the zonal level. These are Network Interface Cards: not physical Network Interface Cards, but their virtualized equivalents, which allow a specific VM to talk with the rest of its virtual network.
* Zone-redundant service: a service which Azure automatically replicates across the zones of a region, like an SQL database or zone-redundant storage.
    * One class of zone-redundant services is Event Hubs. These handle processing big-data streams; they're used to handle telemetry, IoT device streams, application logs, clickstream data, and real-time analytics pipelines. Once this data has been comprehended and processed into something coherent, it can go out to Functions, Databricks, Stream Analytics, or various databases and storage solutions.
* Non-regional services: a service always available from the Azure cloud as a whole, and resilient against zone-wide and even region-wide outages.

### Data Centers
The foundational building block of the Azure cloud, and of all clouds, is the data center. But the point of the cloud, even of a private cloud, is that you, the customer, don't interact with individual data centers directly.

Each data center is equipped with its own physical plant, including multiple independent power systems: multiple grid connections (including one or more onsite substations), diesel generators, battery UPS systems, and/or fuel cells.

Cooling solutions vary widely: sometimes municipal water, sometimes municipal graywater; water might be cooled and recirculated on-site. In cooler climates, air cooling might be enough, so that water cooling can be avoided.

Microsoft's renewables projects are generally not colocated with data centers, and don't feed directly into them, although the company has a lot of renewables PPAs (Power Purchase Agreements). As of 2026, the company's experimenting with solar-assisted facilities, hydrogen fuel cells, and microgrids.

## Network Backbone
The Azure cloud's data centers are connected through a private fiber-optic network, isolated from the Internet as a whole: the Azure Network Backbone.

## Deploying a Resource
When deploying a Resource in Azure, it will most often have a region. Most of the time, you can deploy it to any Region, whatever the Region of its Resource Group might be; but sometimes it will have to be deployed to the same Region as its Resource Group, or to the same Region as another Resource in its group. (VMs might have to be deployed into their VNet's region, for example.)

Once a Resource has been created, its Region is an immutable characteristic. But it can be moved to other Resource Groups, and even to Resource Groups in other Subscriptions, regardless of Region.

The Resource Group has a Region of its own, and its parent Subscription doesn't. The Resource Group's Region is just used to store its metadata.

## The Visualized Network
https://datacenters.microsoft.com/globe/explore/ is worth visiting, to see the Azure network on a physical map. See if you can spot the Via Agrippa, from Marseille to Lyons to northern France, or the Union Pacific route to the US West Coast. The Azure network might look surprisingly maritime; when it needs to go from one rich and politically-aligned region to another, it generally goes to sea. It transits the Suez Canal and the Straits of Malacca, although not the Panama Canal.