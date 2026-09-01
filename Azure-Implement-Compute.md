# Compute
"Compute" or "compute resources" means the processing power used to run code. Compute resources include [virtual machines](Azure-Implement-VMs), [containers](Azure-Implement-Containers), [serverless functions](Azure-Implement-Native-Functions), [workflows](Azure-Implement-Native-LogicApps), and anything else that executes code on your behalf.

Compute requires active CPU or GPU time. This is energy-intensive; and not only that, you can't simply take an amount of electricity and turn it into compute. You also need a CPU or GPU: one of the few kinds of device in the world that are built to tolerances so fine that the positions of individual atoms matter.

Because of this, compute is expensive, whether it's purchased from a cloud provider, or generated onsite by a server your organization owns. Storage and networking can be scaled easily, with simpler devices built to looser tolerances. Compute can't be.

And because of this, cloud architecture focuses on reducing the amount of compute needed to perform a given task. Azure's [Functions](Azure-Implement-Native-Functions), [Azure Logic Apps](Azure-Implement-Native-LogicApps), and [Spot VM pricing](CloudPhilosophy-ConsumptionBasedPricing#spot-vms) are all ways of using compute more efficiently.

## How is Compute Quantified?
Workloads are the pieces of work that your compute carries out. When the task is completed, the workload ends -- although some workloads intentionally run indefinitely. (And others run indefinitely by mistake, but Azure offers [tools to catch that](CloudPhilosophy-Benefits-Manageability#monitoring-health-of-compute-instances).)

In the Azure cloud, compute is measured, and billed, in vCPU-seconds for CPU workloads, FLOP-seconds for GPU workloads (including machine-learning ones). These measurements record how long your code runs, and how much CPU or GPU power it consumes while running.

## Why does Compute Matter?
No application can exist without compute. Your choice -- or rather, your chosen mix -- of compute resources will determine how efficient, how scalable, and how maintainable your application will be.