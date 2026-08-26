# Azure Advisor
Azure Advisor is a standalone service accessible from the [Azure Portal](Azure-MgmtGov-Tools-Portal). Drawing off of the same information sources that Azure Portal uses, including telemetry gathered or collated by [Azure Monitor](Azure-MgmtGov-Tools-Monitor), it offers recommendations for how to optimize your estate.

It has five categories of recommendations:

## Cost Recommendations
Ways of minimizing your expenditures on [compute](Azure-Implement-Compute) and [storage](Azure-Storage). Common recommendations include idle or underutilized resources, ones that can be shrunk to fit their workloads, and chances to [reserve compute](CloudPhilosophy-ConsumptionBasedPricing#reservations) to process persistent workloads more consistently.

As discussed in [Cost Management](Azure-MgmtGov-CostManagement), Microsoft isn't going for vendor lock-in and nickel-and-diming with Azure. Their goal is to create an efficient, cheap, reliable cloud, that customers move into and stay with because they want to, not because they have no other choice.

## Security Recommendations
Automated checks for the sort of security issues discussed in [Networking](Azure-Networking) and [IAS](Azure-IAS). These recommendations actually appear on [Defender for Cloud](Azure-IAS-Defender)'s dashboard, but that's not important for the AZ-900.

## Performance Recommendations
Ways of improving your estate's performance, ideally without increasing your expenditure.

Cloud estates are often held back by things other than the number and clock speed of their [compute resources](Azure-Implement); a lot of Advisor's recommendations focus on [networking performance tools](Azure-Networking-Performance) and your [integration](Azure-Integration) choices.

## Reliability Recommendations
Advice for keeping your estate available, responsive, and able to recover from disasters. This means [storage](Azure-Storage) recommendations, but also [integration](Azure-Integration), and bits and pieces of everything else.

## Operational Excellence
A catch-all for other improvements: process efficiency, better organization, better resource managability. Much like [Management and Governance](Azure-MgmtGov) tools, Operational Excellence recommendations won't produce direct benefits for your cloud estate, but they'll make other benefits more attainable.