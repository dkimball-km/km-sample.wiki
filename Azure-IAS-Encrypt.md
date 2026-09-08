# Encryption
Encryption consists of taking data in what's called cleartext, and turning it into ciphertext, a seemingly-meaningless jumble of material that can only be decrypted by someone who has the right key... or by someone who found a way to extract meaning from the jumbled characters without the key, through a [side-channel attack](https://en.wikipedia.org/wiki/Side-channel_attack). These attacks, [and their countermeasures](https://en.wikipedia.org/wiki/Padding_(cryptography)), are an interesting subject in their own right, but they're outside the scope of the AZ-900.

Encryption has a long, dramatic history, complex underlying math, and fraught politics; but Azure makes it as simple as possible to implement, providing a generous set of turnkey [PaaS](CloudPhilosophy-TypesAndEstates#paas) services.

Encryption is an important part of the AZ-900, because it's a vital part of every cloud estate. A failure of encryption means that the whole world will have access to all of your estate's data: an enormous data breach which can ruin a lot of lives.

# Keys
To encrypt data, you need a piece of information to encrypt it with; this is called your key. Keys are one of several kinds of secrets, all of which are only useful for security if they're kept confidential.

Azure provides the [Key Vault](Azure-IAS-Encrypt-KeyManagement#Key-Vault) for storing keys, and [an option](Azure-IAS-Encrypt-KeyManagement#MMK) for Microsoft to manage the keys itself; using one of these two is strongly recommended.

You may have heard of "public keys," which are used to verify that a certain piece of information came from a certain organization. Those are used in [public-key cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography), also called asymmetric cryptography, which uses one key that's published to the world and another that's kept private. Public-key cryptography can allow an organization to sign messages, proving that they did in fact send the message; or it can allow anyone to send a message that only one organization can read. But it's outside the scope of the AZ-900.

Most Azure encryption is the more straightforward [symmetric cryptography](https://en.wikipedia.org/wiki/Symmetric-key_algorithm), where the same key is used to encrypt and decrypt the data. This makes it all the more important to encrypt your data properly.

## [Key Management](Azure-IAS-Encrypt-KeyManagement)
This is its own subject, discussed in [its own article](Azure-IAS-Encrypt-KeyManagement). Azure provides dedicated key storage in [Azure Key Vault](Azure-IAS-Encrypt-KeyManagement#Key-Vault), and an option for [Microsoft-Managed Keys (MMKs)](Azure-IAS-Encrypt-KeyManagement#MMK). Using one of these two is strongly recommended.

# At Rest, In Transit, In Use
Data can exist in three states, and Azure supports encrypting it in all three. (The tradeoff is that encrypted data is slower to work with; data in use is not always encrypted, especially not when it's used in a small, well-secured subnet.)

## Encryption At Rest
This is when data is stored, whether on physical disks, or in databases, or otherwise in storage accounts.

When you're using an Azure [storage service](Azure-StorageTypes), data is always encrypted at rest, using AES-256 and other industry-standard encryption tools, through the Storage Service Encryption (SSE) service. This encryption at rest can't be disabled.

But if you use your own database, running it on a [VM](Azure-Implement-VMs), encryption is only present if you enable it.

Encryption at rest is extremely strongly recommended, as part of [defense in depth](Azure-IAS-IntraNetworkSecurity-DefenseInDepth).

## Encryption In Transit
This is when data is being sent over [any network](Azure-Networking), whether within a [subnet](Azure-Networking-Subnets), or out of the Azure cloud into another part of a [hybrid](CloudPhilosophy-TypesAndEstates#hybrid-cloud) or [multi-cloud](CloudPhilosophy-TypesAndEstates#multi-cloud) [estate](CloudPhilosophy-TypesAndEstates#cloud-estates), or into or out of your cloud entirely.

Azure services communicating across the estate boundary (or from your Azure part of your estate to other parts of it, in a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) or [multi-cloud](CloudPhilosophy-TypesAndEstates#multi-cloud) [estate](CloudPhilosophy-TypesAndEstates#cloud-estates), including those sending traffic to other Azure estates, will always use [TLS/SSL](https://en.wikipedia.org/wiki/Transport_Layer_Security), an industry-standard solution for encryption in transit. This can't be disabled.

But this encryption isn't universal. Traffic that originates with one of your [microservices](Azure-Implement-Architectures-Microservices), or with one of your custom [APIs](Azure-Networking-Performance-APIManagement#what-are-apis), is not encrypted unless you encrypt it. And it's normally wise to do so, when crossing estate boundaries.

Traffic within a [VNet](Azure-Networking-VNets) is not encrypted in transit by default, but encryption can be enabled.

Microsoft also provides other functionality to encrypt data being sent into or out from the Azure cloud, but this is outside the scope of the AZ-900.

### Tradeoffs of Encryption in Transit
Encryption in transit is very safe, but it also slows things down.

Some data should always be encrypted in transit: [PHI (protected health information)](https://en.wikipedia.org/wiki/Protected_health_information), [PII (personally-identifying information)](https://en.wikipedia.org/wiki/Personal_data), billing information, classified information, and anything covered by regulatory compliance.

For everything else, there's a tradeoff. How sensitive is this information? How important is it to keep it confidential? How much latency and bandwidth do we have?

If encryption in transit isn't practical, careful use of [network controls](Azure-IAS-NetworkControls) can mitigate the risks.

And sometimes the risks are slight to nonexistent. A weather monitoring network using [Event Hub](Azure-Integration-EventHub) is unlikely to use encryption. They'll publish their aggregate readings in the end; they aren't concerned if other people read the same monitors that they read.

But even some Event Hub applications will use encryption in flight. Live service games will use encryption as a way to make cheating a bit harder, while a ticket sales system will obviously need encryption, since billing information is being transmitted.

## Encryption In Use
This is when data is in memory, being processed by one of your [microservices](Azure-Implement-Architectures-Microservices) or by other [compute](Azure-Implement-Compute) options, whether [VMs](Azure-Implement-VMs) or [native compute](Azure-Implement-Native).

Azure provides [Confidential Computing](https://learn.microsoft.com/en-us/azure/confidential-computing/overview), which allows [VMs](Azure-Implement-VMs) and [containers](Azure-Implement-Native-Containers) to run encrypted-in-use. This encrypted data can't even be seen by their respective [hypervisors](Azure-Implement-VMs#hypervisors), the host OS (and any viruses that might be running on it), your own system administrators, or attackers with physical access to the relevant data center.

The tradeoff is that Confidential Computing is slower and more expensive than the ordinary sort of compute. A cloud estate is wildly unlikely to use Confidential Computing for everything. But if you have data that needs to be [encrypted in transit](Azure-IAS-Encrypt#Tradeoffs-of-Encryption-in-Transit), you should consider encrypting it in use as well. And even a quite small estate -- an e-commerce startup, for example -- might have data that needs encryption of this sort.