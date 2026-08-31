# Administrative Tools
Azure contains four families of automation-friendly tools. It provides three ways of using a command line; it also lets your tools use Azure SDKs (Software Development Kits) for a variety of languages.

All command line tools, and the Azure SDK, are very well suited to logging. You can record exactly what change was made to your estate, when it was made, and which identity made it.

Command-line tools and SDKs operate on [both the control plane and the data plane](Azure-MgmtGov-ControlAndDataPlanes).

## Azure CLI
The basic Azure CLI can integrate with an OS command line, allowing you to issue commands to Azure through batch files or other software tools, or by hand if desired.

It outputs JSON text objects, which all programming languages can easily parse. It's widely used in DevOps, and for cross-platform automation (including use in [multicloud estates](CloudPhilosophy-TypesAndEstates#multi-cloud)).

## Azure PowerShell
A set of commandlets for PowerShell, which can be installed locally to streamline your estate management. It offers the same functionality as the Azure CLI.

It outputs .NET objects, which include tags and type information, and are very well-suited to Windows administration tools. It's widely used by Azure administrators.

While they originate in the Windows ecosystem and are most widely used there, both PowerShell itself (called PowerShell Core) and Azure PowerShell run on Linux and MacOS.

## Azure Cloud Shell
The Cloud Shell offers a command line accessible from anywhere that can log in to your estate. When using it, you don't have to install anything locally, on the system that's using it.

Cloud Shell incorporates the features of the Azure CLI and Azure PowerShell, along with other tools. It comes with persistent storage through an [Azure fileshare](Azure-StorageTypes-Files).

## Azure SDKs
Azure provides SDKs for a variety of popular languages: the .NET family and C++, but also Java, Python, Javascript, Go, and Rust.

These allow you to write code to directly interact with your cloud estate, making it easy for your [microservices](Azure-Implement-Architectures-Microservices) to interact with Azure services in Azure's native idiom.

The Azure SDKs allow you to make changes in both the control and data planes. They should be used with caution, but if you wanted to write your own [Azure Portal](Azure-MgmtGov-Tools-Portal), you could.

The resulting hand-written Portal wouldn't be implemented in quite the same way that Azure implements itself, but it would be close, and it could be made fully feature-equivalent if you cared to take the time. (Under the hood, Azure primarily uses [ARM](Azure-MgmtGov-ResourceManager) API calls.)

## REST APIs
Azure provides standard REST-based HTTP APIs for the same Azure tasks that the control plane and the SDKs can carry out. This doesn't have to mean much, and it won't mean much for a non-programmer. Just be assured that Azure code can carry out tasks without having to generate and run command-line prompts.