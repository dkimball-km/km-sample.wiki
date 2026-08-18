# Device Management in Entra ID
Device management is how Azure keeps devices that can't possibly be part of the [tenant](Azure-IAS-IdentityTools-EntraID#Tenants) from logging in to it. This used to be straightforward, but [BYOD](https://en.wikipedia.org/wiki/Bring_your_own_device) adds some complications.

In [Entra ID](Azure-IAS-IdentityTools-EntraID), devices exist in four states:

## AD Registered
This is the usual solution for BYOD.

The device is known to [Entra ID](Azure-IAS-IdentityTools-EntraID), and is associated with a particular identity. An identity [isn't necessarily a person](Azure-IAS-Identity#what-is-and-isnt-an-identity), but it will normally be a person in this case; the rest of this writeup will use "user" interchangeably with "identity."

The user signs in to the device with a local account, and Entra ID trusts the device to authenticate them. Once signed in, they're allowed into the Entra ID [tenant](Azure-IAS-IdentityTools-EntraID#Tenants).

The device is associated with a particular user identity. Other users known to Entra ID can still log in to the device if they happen to have accounts on it (this is rare with phones, but can happen with laptops), but only the associated user identity can use the device to get into the Entra ID tenant.

## AD Joined
This is the traditional, non-BYOD way of being part of an [Entra ID](Azure-IAS-IdentityTools-EntraID) [tenant](Azure-IAS-IdentityTools-EntraID#Tenants).

The device in question is known to Entra ID, and associated with the organization; it's typically an organization-owned desktop, but laptops and mobile devices are also allowed.

The user signs in with an Entra ID account directly, and so gains access to the tenant; the device is fully joined to the tenant.

## Hybrid Azure AD Joined
This is the usual [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) solution.

The device is part of an on-premises [Active Directory (AD)](Azure-IAS-IdentityTools-AD) tenant, which is known to [Entra ID](Azure-IAS-IdentityTools-EntraID) through [Entra Connect](Azure-IAS-IdentityTools-EntraID#Entra-Connect).

The user logs in to the Active Directory tenant, and from there to Entra ID.

## Intune
More robust, detailed device management can be done through [Intune](https://learn.microsoft.com/en-us/intune/fundamentals/what-is-intune), the Microsoft Endpoint Manager, which is outside the scope of the AZ-900.