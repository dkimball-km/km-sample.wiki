# Stateless Software Architecture
A stateless software architecture is one where no server instance remembers anything about previous requests.

Instead, a server is presented a given state of affairs all at once; it makes a decision about that state of affairs and returns a result; and then, perhaps it receives a followup to that previous situation, or perhaps it's presented with something completely different.

"Stateless" doesn't mean that no state exists; it means that state isn't stored in a given session. Instead, the state object is stored somewhere else, or is composed or derived on the fly when it's needed.

## What Problem Does Statelessness Solve?
The original forms of computer networking were stateful. You connected to another system, you had a series of interactions for the lifetime of your session, and then you disconnected.

This worked very well for mainframes, where the user logged in, gave the mainframe his full attention, and then logged out. It worked for Telnet, FTP, and BBSes once a few more rules were added: time limits for a session, and timeouts after which an inactive session was disconnected. (These were often present on mainframes as well.)

But this model broke down on the Web, where users get distracted, windows get closed, connections get cut, and so a system quickly ended up with large numbers of low-quality sessions that maybe ought to be closed or maybe not. These sessions, especially the fully abandoned ones, are called "ghost sessions;" they waste system resources (including locks as well as memory), and make a system difficult to scale.

## Stateless Architectures
A stateless design, again, is an architecture where the server does not store session state.

### Statelessness as a Web Solution
The first architecture, the one used on the Web, was to put the state in the browser. The browser stored all state, in a mix of cookies and tokens. It presented that state to the server, the server processed it and gave it back, and the browser updated it accordingly. If the browser never showed up again with the same cookie, this didn't matter; only the browser, not the server, was tracking this session.

This model solved the problem of ghost sessions, but it created new problems of its own. Web browsers weren't designed to handle this level of complexity in their data, and user experience was poor.

Early AJAX applications were stateless using this model, and encountered these limitations. Because they put all the state in the browser, they frequently reloaded and regenerated their pages, making the UX unresponsive. They also broke if you ever hit the Back button; this was called "brittle navigation."

### Other Stateless Architectures
Other stateless architectures would put the state in:
* A distributed cache, as with Redis
* A database that multiple servers can read from and write to
* A message queue
* A storage blob (for files the user uploads; the storage system just holds strings of bytes, and leaves it to other applications to interpret them)
* A JWT token (for authentication)

And in some architectures, there's no place that stores the state at all; it's constructed on demand. (But, as noted above, this doesn't mean that the state doesn't exist at all.)

In the interest of efficiency, modern systems don't pass the entire state object around. Instead, they pass an identifier referencing it, and pull in information as needed, using that identifier to get data from wherever it's stored.

# Advantages of Statelessness
With a stateless architecture, you can handle any number of users disconnecting in the middle of a session.

You can do horizontal scaling, by creating any number of parallel servers running the same software. With parallel servers running, the next event in the user's session can be processed by any of those servers.

This makes load balancing possible. If there are eight servers, and the user logs in on overcrowded server 1, you can shunt them to idle server 7 -- and then to some other server again, if server 7 gets busy, or if processing power frees up on another one.

# Statelessness in the Cloud
The pattern used today, by Azure, AWS, and Google Cloud, is to put state into distributed systems:
* Authentication lives in a JWT token
* The user profile lives in a database accessible to all servers
* Shopping carts are Redis caches
* Workflow progress is in a message queue
* Files are uploaded into blob storage

This makes the user experience better than it was with early AJAX, while keeping the work fully parallelizable.

Any number of servers can be spun up if necessary in parallel, and users can interact with any of them at any time. The user's data can go to server 7 for the first interaction, server 3 for the second, server 19 for the third -- and his experience will be that of interacting seamlessly with a single application.

This approach makes [autoscaling](Azure-MgmtGov-Tools-Monitor#azure-autoscale) (especially horizontal scaling) possible, and allows cloud-based applications to be self-healing, using autoscaling and health-based replacement.

# Statelessness and Security
There are further security elements in stateless systems. JWT tokens are briefly mentioned above. There are also OAuth2, OpenID Connect, signed tokens, short-lived and expiring credentials, and claims-based identity.

These subjects are discussed in more detail in [Identity, Access, Security](Azure-IAS).

# Statelessness and Azure Compute
Azure App Service, Azure Functions, and Kubernetes require stateless designs, if you want to use horizontal scaling. You can run stateful workloads in all of these services, but they won't scale.