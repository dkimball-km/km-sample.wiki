# Overview and Benefits
Cloud marketing presents itself as something totally new: a flexible, responsive, diffuse, self-disrupting, near-chaotic solution, that can adapt to an ever-changing world. But in truth, the cloud is firmly grounded in the history of computing, with an ancestry running back to IBM's CP-40 in the 1960s. And its primary benefits are stability, reliability, and efficiency in various forms.

Its ability to quickly provision and de-provision hardware to your network, to allow smooth ramping-up and ramping-down, echoes the actual sense in which the world is ever-changing. The price of oil, the amount of traffic on a highway, the number of court cases on a docket, can change drastically from one time to the next. But there have been no changes on the scale of inventing gasoline, or highways, or courts, for many decades now.

# 1960s-1970s: The First Wisps of Cloud
The first forerunner of the cloud was virtualization, which sought to give each user their own virtual machine, all running on a shared mainframe. IBM experimented with this in the 1960s, and fully deployed this in the 1970s, introducing the hypervisor model which cloud systems still use today.

(A hypervisor is also called a Virtual Machine Monitor; it creates virtual machines on a host machine, and removes them when they're no longer needed. The name comes from how the kernel of an operating system was formerly called its supervisor; a hypervisor is a supervisor of supervisors, a creator and deleter of kernels and the machines associated with them. Unlike an emulator, which simulates hardware in software, a hypervisor runs its virtual machines directly on its host hardware.)

# Early 1990s: Virtualization, Beowulf, Cluster Computing
In 1994, NASA inverted the virtualization model, and created a virtual supercomputer out of many desktops running in parallel. This was the first Beowulf cluster, which quickly caught on with universities; few of them could afford supercomputers, but most had a closet full of old desktops somewhere.

This model came to be known as cluster computing. It smoothed the way for the cloud by introducing distributed scheduling, fault tolerance (so that if a single old desktop went down, its workload would have been saved by the dispatcher, which could send it to another old desktop instead), parallel execution, and an idea of scaling out rather than up.

## The Term "Cloud Computing"
The term "cloud computing" was coined in this era, in fact in 1993, before the first Beowulf cluster. It was originally a term used by AT&T and an Apple spinoff, General Magic, for how a program could interact with many other Internet presences at once -- a use not related to modern cloud computing.

# Late 1990s: Grid Computing
The natural next step from cluster computing was grid computing: institutions networked their Beowulf clusters into superclusters which could distribute work geographically, allowing more reliability, but also ensuring that the clusters would spend less time sitting idle. This "shared compute" allowed more work to be done per computer in the clusters; while distributing the workload led to pay-per-use and allocation-based models.

The XenoServers project at Cambridge, in 1999, included a vision of what was clearly an IaaS cloud: a global compute grid, where users could run workloads anywhere and everywhere in the world.

One piece of software to come out of the XenoServers project was the open-source Xen hypervisor, a competitor to an existing commercial hypervisor, VMWare's ESXi.

# 2002-2006: Amazon Web Services
Amazon Web Services, the first commercial cloud, was founded three years after the XenoServers project, in 2002. It was initially an internal solution for Amazon, helping the company standardize on a single set of non-differentiating software; Amazon soon found that this solution was highly compatible with Merchant.com, their turnkey solution for providing e-commerce as a service. From here it was a very short step to selling processing power on demand (EC2, the Amazon Elastic Compute Cloud), storage as a service (S3), databases as a service (RDS), and various other products; the Amazon cloud was well-established as a business model by 2006.

# 2006-2012: The Cloud Rush
The next six years saw a blizzard of activity. Netflix converted from mailing DVDs to cloud-facilitated video streaming in 2007; Google and IBM released an academic cloud in 2008, while Google also released the first form of its commercial cloud in that year. Microsoft announced its cloud, Azure, in 2008 and released it in 2010. NASA released an open-source cloud management suite, Nebula, in 2009; the French government began work on a national cloud in the same year. IBM released a standalone cloud, commercial and independent of Google, in 2011; Oracle announced a cloud in 2012; Docker in 2013. The US government developed cloud accreditation standards, FedRAMP, in 2011.

# 2012-present: The Mature Cloud
As of this writing in 2026, the cloud seems to be the culmination of virtualization, Beowulf clusters, and grid computing. Nothing has evolved yet to displace it.

Or rather, everything that displaces it is also called the cloud. New cloud services are rolled out, and old ones depreciated. Even new models of providing resources to customers can be devised. Very few of the services introduced in 2006, or in 2013 for that matter, would be called state-of-the-art today.