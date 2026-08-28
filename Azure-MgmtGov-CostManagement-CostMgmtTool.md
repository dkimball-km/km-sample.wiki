# Microsoft Cost Management
The Cost Management tool provides visual overviews that help you to detect and remove anything you've accidentally provisioned, and to generally watch over your cloud estate and keep spending from getting out of control.

Conceptually, Cost Management is the financial observability layer, just as [Defender for Cloud](Azure-IAS-Defender) is the security observability layer. Again like Defender for Cloud, it also has an enforcement role, setting budgets and triggering automated actions in response to them. It works closely with [tagging](Azure-MgmtGov-Organization-Tagging).

Use it in conjunction with [Azure Advisor](Azure-MgmtGov-Tools-Advisor#cost-recommendations), which can spot idle resources; and maybe with the [Pricing Calculator](Azure-MgmtGov-CostManagement-BeforeDeployment#pricing-calculator), which can be used even after deployment, and can offer detailed estimates of where your money is going (and will go, if your estate changes).

As part of Azure's philosophy of not gouging the customer, the Cost Management tool is free with every estate. You'll never be charged for any use you make of it.

It's not limited to Azure, if you're in a [multicloud estate](CloudPhilosophy-TypesAndEstates#multi-cloud). Even without [Azure Arc](Azure-MgmtGov-Tools-Arc) installed, Cost Management can understand AWS estates, and can offer pricing recommendations for them too.

## Cost Analysis
Cost Analysis gives you a visual overview of your cloud estate's costs, and lets you choose among a variety of views: billing cycle, [Region](Azure-PhysicalImplementation#Regions), [Resource](Azure-LogicalOrganization#Resource), etc. It can show aggregate costs by [subscription, resource group, or service type](Azure-LogicalOrganization), or by [tag](Azure-MgmtGov-Organization-Tagging); and it shows accumulated costs over time.

Common tasks are spotting a spend increase after a new deployment, identifying idle resources in non-production subscriptions, and checking that [tagging](Azure-MgmtGov-Organization-Tagging) and budgeting are working as intended.

It can forecast future spending, show actual versus amortized costs (important for [reservations](Azure-MgmtGov-CostManagement-Optimizations#Reservations)), and export data to [storage](Azure-StorageTypes) for long-term analysis.

### Tagging
Azure's [tags](Azure-MgmtGov-Organization-Tagging) have a major role in tracking your estate's budget and expenditures. Cost Management is dependent on them, and makes it easy to go over to the [Azure Portal](Azure-MgmtGov-Tools-Portal) and apply or edit them.

Tags have roles in other things too; but budget tracking is a major use. Take care to apply them consistently, as discussed in [their article](Azure-MgmtGov-Organization-Tagging).

## Cost Alerts
Cost Management can generate three kinds of alerts: budget alerts, credit alerts, and department spending quota alerts. Its Cost Alerts section is a single location in which to view all three types.

### Budget alerts
Budget alerts inform you when spending hits or exceeds a threshold you set. (Budgets are set in the Azure Portal, which sets them by cost; or in the Azure Consumption API, which can set them by either cost or usage.) They appear in the Azure Portal, and in Cost Management's Cost Alerts view. Whenever a budget alert is generated, an e-mail is sent to everyone on the associated mailing list.

### Credit alerts
Credit alerts apply to organizations with Microsoft Customer Agreements (MCAs) and the older Enterprise Agreements (EAs) (discussed in [Subscription Type](Azure-MgmtGov-CostManagement-Drivers#subscription-type)).

These alerts inform you when you've spent 90% of your Azure Prepayment; and again at 100%, when you've exhausted it. When your activity continues in the Azure cloud after your pre-payment is exhausted, you'll be billed for that activity as it occurs, unless and until you establish a new pre-payment.

### Department spending quota alerts
Department spending quota alerts are unique to Enterprise Agreement (EA) customers; they inform you when department spending reaches a given percentage of its assigned quota. These alerts also send out e-mails, as well as appearing in cost alerts.

## Budgets
Budgets are soft spending limits. They can be capped for a given [subscription, resource group, or service type](Azure-LogicalOrganization). When they're created, they also create a [budget alert](Azure-MgmtGov-CostManagement-CostMgmtTool#Budget-Alerts).

Budgets can be set up to trigger automated actions by your estate's [Management and Governance tools](Azure-MgmtGov-Tools), using [Logic Apps](Azure-Integration-LogicApps) (or other tools outside the AZ-900's scope).

Logic Apps are a full (if lightweight) programming language, so you can make a budget event trigger whatever behavior or behaviors you want; if you wanted a budget overrun to launch a game of Tetris, you could do that. More to the point, you could shut down certain non-production activities at 80% of total budget, or send a pager notification at 95%.

## [Cost Optimizations](CloudPhilosophy-ConsumptionBasedPricing)
There are three categories of cost optimization tested on the AZ-900. They're discussed in [their own article](CloudPhilosophy-ConsumptionBasedPricing), which you've already seen if you've been reading this wiki in order.