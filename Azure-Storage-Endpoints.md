# Storage Account Endpoints
Storage accounts are accessed through HTTPS endpoints, in a [REST](https://en.wikipedia.org/wiki/REST) software architecture: [stateless](Azure-Implement-Architectures-Stateless), scalable, and familiar for the Web. This approach provides cross-platform compatibility, as well as easy compatibility among internal Azure components.

## Naming an Endpoint
A storage account must have a globally unique name within Azure -- because this name becomes part of the storage account's [DNS](Azure-Networking-DNS) record. Azure gives 3-24 characters; you're limited to numbers and lowercase ASCII.

The resulting endpoints will have names like:

* Blob storage: https://ourname.blob.core.windows.net
* Data Lake Storage Gen2: https://ourname.dfs.core.windows.net
    * Sort of. A data lake is an overlay on Blob Storage, so you actually get two endpoints:
        * dfs.core.windows.net for interactions with the Data Lake filesystem
        * blob.core.windows.net when interacting with individual blobs, through the underlying Blob Storage
* Azure Files: https://ourname.file.core.windows.net
* Queue Storage: https://ourname.queue.core.windows.net
* Table Storage: https://ourname.table.core.windows.net

## Security and Access
Data in the Azure cloud is always encrypted when stored on disk ([Encrypted At Rest](Azure-IAS-Encrypt#encryption-at-rest)), and so endpoints are always HTTPS rather than HTTP.

Access to endpoints is controlled by [SAS tokens](Azure-IAS-SecuringIDs-AuthMethods#SAS-tokens) and [AD identity](Azure-IAS-SecuringIDs-AuthMethods#AD-Identity).

Endpoints, whether storage or other, can be exposed globally, or made private (accessible only within a particular [Virtual Network](Azure-Networking-VNets)), or given intermediate levels of access. For more details, see [Endpoints](Azure-Networking-Endpoints) in [Networking](Azure-Networking).

## Advantages
Use of HTTPS for endpoints makes storage easier to scale, while preserving high performance.

HTTPS endpoints also make it possible to use estate-wide [DNS](Azure-Networking-DNS) [routing](Azure-Networking-Routing) for failover, and facilitates cross-platform compatibility. This is a REST architecture, and so anything that can speak REST, can see the endpoint, and can present the right credentials, can access a given storage endpoint.

And they make it easy to make internal changes to these services, while the user experience remains the same.