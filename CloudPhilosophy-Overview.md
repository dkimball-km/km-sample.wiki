The cloud is a client-server architecture with a virtualized server, hosted in the cloud in question (typically an onsite cloud or one of the big three clouds, Amazon, Google, or Microsoft). 

The cloud is the server side of a client-server architecture; except that the server is distributed, resilient, and upgradeable, its load-balancing is internal, and all the details are handled by someone else.

When using cloud services, the computer itself is _almost_ a dumb terminal. But it's still responsible for rendering and caching, offline storage, and local logic. It's a client-server architecture with a virtualized server; the computer is the VB6 client, the cloud is the MUMPS database.

Cloud computing allows you to rent computer functionality -- processing power, storage space, databases, networking connections, virtual machines -- through your Internet connection, rather than owning it, and setting up and maintaining it yourself. It's the computerized equivalent of hiring temp workers.

Or rather, there are three modes of cloud computing:
* [IaaS](CloudPhilosophy-ServiceTypes-IaaS), Infrastructure as a Service, roughly like hiring temp workers
* [PaaS](CloudPhilosophy-ServiceTypes-PaaS), Platform as a Service, a bit like hiring a whole team of specialists at once
* [SaaS](CloudPhilosophy-ServiceTypes-SaaS), equivalent to hiring a general contractor; or to contracting out software in the same way that you contract out the cafeteria or the janitors. SaaS is not reliably achievable, but can save an organization a great deal of trouble.

Imagine a company, with its own servers and functionality on-site, that expects a high rate of traffic during a new product launch. Instead of buying more servers, and finding themselves overprovisioned after the rush ends, they can rent server-like functionality from a cloud services provider, and stop renting it once the rush is complete.

This offers significant accounting benefits, by converting hardware spend from CAPEX to OPEX. This is only a benefit because of the way accounting works at the present; depreciation schedules are hard to get just right, resale and replacement values for a given item can be quite different, and you're taxed based on whatever your conclusions about your assets are. It can make more sense for a company to avoid the whole situation, and buy only what they need.

But the cloud offers more benefits than accounting ones alone; a company now has the option of renting processing power from someone else's data centers, rather than setting up data centers of their own. Small, non-technical companies particularly benefit from the cloud. Large non-technical companies can also benefit here. Why should a hospital network, or an oilfield services provider, or a chain of restaurants, have to make decisions about which coolant to use in its data centers?

A large technical company can derive many benefits from using a cloud instead of its own data centers; in particular, clouds are geographically distributed, and so offer safety against both natural disasters and even a certain level of political trouble. These are the High Availability and Reliability pillars of cloud benefits, discussed elsewhere.

The one kind of company that doesn't benefit much from the cloud is small, highly technical organizations... such as all the startups who loudly trumpeted their use of the cloud back in the late 2010s.