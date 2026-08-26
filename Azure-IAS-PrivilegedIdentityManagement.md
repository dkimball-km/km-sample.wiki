# Privileged Identity Management (PIM)
If you're familiar with Unix, PIM will be instantly recognizable: this is the souped-up, high-security, cloud-enabled version of the sudo command.

If you're not familiar with Unix, the idea is this. In order to set up a system -- whether an OS running on a single server, or a cloud estate -- there has to be a way of doing every possible task, even things like "add and remove [storage resources](Azure-StorageTypes)" and "give another identity the power to do everything." But once the estate is set up, there are all sorts of actions that you don't want to carry out by mistake, and that you don't want an attacker to have easy, convenient access to.

So, to make these actions possible to do when needed, but not easy to do by mistake or maliciously, administrator accounts normally run with the privileges of an ordinary identity. But they have the right to "elevate privilege," taking on a do-anything role for the duration of one task, and then relinquishing it afterwards.

This is the design principle of [Least Privileged Access](Azure-IAS-IntraNetworkSecurity-ZeroTrust#use-least-privilege-access). In Azure, it's implemented by Privileged Identity Management (PIM).

## Partial Privilege
In Unix, there's a "root" account that has power to do everything. Azure instead provides many [roles](Azure-IAS-IntraNetworkSecurity-RBAC#rbac-and-entra-id) for specific tasks. No single role can do literally everything, although Entra ID Global Administrator comes close.

## Eligible and Active Privilege
When an identity has the possibility of taking on an elevated privilege, the identity is said to have an eligible assignment for that privilege. When it has taken on that role, it has an active assignment until it relinquishes it. (As noted below, this often comes with a time limit.)

This follows the security principles of Just In Time (JIT) and Just Enough Access (JEA), [part of the Zero Trust principle of Least-Privilege Access](Azure-IAS-IntraNetworkSecurity-ZeroTrust#use-least-privilege-access).

## Elevated and Escalated Privilege
Elevated privilege is potentially positive: it's the act of granting greater privileges than an identity natively has.

Escalated privilege is always negative: it means that an attacker has managed to acquire privileges that he isn't supposed to have. The system has incorrectly granted elevated privilege to this attacker.

## Two Kinds of Elevated Privilege
PIM manages two sets of elevated-privilege roles, [EntraID and RBAC](Azure-IAS-IntraNetworkSecurity-RBAC#rbac-and-entra-id).

[EntraID](Azure-IAS-IdentityTools-EntraID) and [RBAC](Azure-IAS-IntraNetworkSecurity-RBAC) confer the roles; PIM determines when you can and can't use them.

## Limitations and Safety Controls
PIM-elevated roles can and should be kept secure. Few cloud estates have very many administrators, so even if most identities use [passwords](Azure-IAS-SecuringIDs-AuthMethods#passwords) most of the time, you can issue [FIDO2 hard tokens](Azure-IAS-SecuringIDs-AuthMethods#fido2) to your administrators, and require them to use these tokens when elevating privileges.

Azure PIM also offers some turn-key security features that are out of scope for the AZ-900. An elevation event can be associated with a particular ticket; it can be given a time limit; all actions taken while elevated can be audited; access can be periodically reviewed; and other security measures can be taken as well.

## Example
A change has finished being developed, and is ready to go to production. The developer creates a request to have it deployed. He includes the ticket number that justified the change, the testing that was carried out, and the planned date and time for deployment. His manager reviews the ticket, and adds her sign-off as well.

Then, at the scheduled time, a program running with the identity used for deployment (which operates automatically, and no humans log in as) views the ticket. It confirms that it is as it should be, and requests its elevation credential from [Key Vault](Azure-IAS-Encrypt-KeyManagement#key-vault). It then submits the request to elevate, the elevation credential, and the ticket number from the change request to PIM.

PIM reviews them and approves the request. It gives the program a 3-second elevation; for the next 3 seconds, it can now make changes in production.

The deployment program makes the change in 0.71 seconds, and de-elevates its privileges.