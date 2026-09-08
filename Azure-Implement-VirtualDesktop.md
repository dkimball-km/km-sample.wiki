# Azure Virtual Desktop (AVD)
Azure Virtual Desktop (AVD) is a turnkey replacement for existing desktop-virtualization software, like Citrix and VMWare Horizon.

AVD runs the user's desktop in the cloud; the user's device, with which they log in to the virtual desktop, becomes a thin client. It receives information from the virtual-desktop software, and sends back keypresses and mouse clicks.

This desktop virtualization works across many operating systems, and even allows serving the desktop through HTML5.

Microsoft has also developed ways to integrate software from a virtual desktop with the user's main desktop, even across operating systems.

(Because the user's desktop is using a small slice of Azure [compute](Azure-Implement-Compute), Microsoft's training materials classify AVD as part of Compute. But it's heavily dependent on [IAS](Azure-IAS) concerns.)

# Advantages
Desktop virtualization in general means that there's little risk of sensitive data ending up on the user's device, and can allow very low latency. It also makes sure that teams have standard environments, and can be particularly beneficial for support teams.

Azure Virtual Desktop is good for distributed workforces. It's a consistent, secure environment for contractors and offshore teams; it makes it easy to onboard and offboard employees, without having to provision and de-provision hardware; it facilitates BYOD, allowing Windows apps to run on Mac OS, Linux, and Chrome; and it keeps sensitive data off personal devices.

Azure Virtual Desktop can run multiple users' sessions in a shared [Virtual Machine](Azure-Implement-VMs). The sessions remain isolated from each other, but the overhead involved in running them is much reduced. This feature is called Windows 10/11 Enterprise Multi-Session.

And when using the Azure Virtual Desktop in a purely Azure cloud estate, data never leaves the Azure cloud.

# Security Management
Everything here is regulated by [EntraID](Azure-IAS-IdentityTools-EntraID), the Azure cloud's standard identity-management software.

# Implementation
This is not on the AZ-900. But if you're curious:

Under the hood, AVD has four components:
* Host Pool -- a group of [VMs](Azure-Implement-VMs) that can potentially be used to serve sessions.
* Session Hosts -- VMs currently serving sessions. (One or more sessions, using Windows 10/11 Enterprise Multi-Session as noted above.)
* FSLogix profiles -- the user profiles themselves, stored in [Azure Files](Azure-StorageTypes-Files) under the hood
* Remote Desktop clients -- the users' thin clients themselves

# Licensing and Cost
Microsoft wants to reduce the complexity that using Citrix or VMWare Horizon in the Azure cloud would create. Or perhaps their old spirit of "embrace, extend, extinguish" isn't dead just yet.

One way or another, Azure Virtual Desktop is as cheap as Microsoft can make it.

If you have a Microsoft 365 or Windows Enterprise license, you get a license for Azure Virtual Desktop, and an unlimited number of seats, at no extra charge.

You still have to pay for the [compute](Azure-Implement-Compute) that your AVD sessions use; but that's where Windows 10/11 Enterprise Multi-Session comes in, reducing the price of that compute as far as possible.