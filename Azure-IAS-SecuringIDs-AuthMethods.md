# Azure Authentication Methods
Now that you've [set up an identity](Azure-IAS-IdentityTools), how will you let them log in, without letting anyone else log in in their place?

As of 2026, the software world has developed three philosophies of login:
* Know Something
* Know Something and Have Something
* Have Something and Be Something

These are industry-wide questions. Azure keeps up with industry standards by supporting all three philosophies, and will implement more as they come to be developed.

## Passwords
"Know Something"

Passwords were the original form of user authentication, originating with military passwords that were shared throughout an encampment and were changed daily.

But passwords aren't an especially good way of authenticating a user. They can't be changed daily, and often are never changed at all. They're hard for humans to remember and easy for computers to guess. They can easily be phished.

And users tend either to write down their passwords on paper (or, even worse, store them on a computer where they can be detected and copied), or to reuse them across sites -- so that a data breach in a small, unimportant site becomes a breach in everything.

But passwords don't require the organization to send its user any physical objects, and they can be set up over an Internet connection with ease.

So it's common for an estate to allow customers to log in with username and password, while requiring its employees to use [MFA](Azure-IAS-SecuringIDs-AuthMethods#MFA) or [passwordless](Azure-IAS-SecuringIDs-AuthMethods#passwordless) authentication.

[Microsoft Entra](Azure-IAS-IdentityTools-EntraID) supports passwords, and adds some security measures to improve them. It allows users to reset their passwords at any time. It maintains a list of banned passwords. It carries out "smart lockout" if it detects an ongoing password-hacking effort, making it resistant to brute-force attacks.

## MFA
"Know Something and Have Something"

Multi-Factor Authentication or MFA, formerly known as Two-Factor Authentication or 2FA, requires the user to know something and have something. First you enter your password; then you enter a code sent to a device, or you pass a biometric scan. This reduces the risk from a stolen or hacked password, at a price in convenience.

Microsoft Entra provides MFA out of the box. Phone calls, text messages, and mobile app notifications are supported.

But being able to receive a communication is only a "weak possession factor." SMS messages can be intercepted, SIM swapping attacks can be done, and phone numbers can be hijacked. That's why you still need a password when using MFA.

It's possible to create a "strong possession factor," a situation where if you can communicate from a device in a certain way, you've given very strong proof that you do in fact have that device. Passwordless authentication is built around these devices.

In most [Entra ID](Azure-IAS-IdentityTools-EntraID) tenants, MFA is the minimum level of security permitted for employees in your organization. Customers might be required to set up MFA as well, or might be permitted to just create a username and password.

Microsoft recommends using one of the Passwordless options for employees, rather than MFA.

## Passwordless
"Have Something and Be or Know Something"

Passwordless authentication uses a trusted device, creating a "strong possession factor." When you prove your identity to it, and then have it send a message to Microsoft Entra or ActiveDirectory, you've proven two things: that you have the device, and either that you know your PIN or that you passed a biometric scan. Because of this, you don't need a password.

The thing you know -- or the biometric scan you pass -- unlocks a passkey. The passkey is then used to pass a challenge that EntraID sends, and the result, called the signature, is sent to EntraID. EntraID then checks the signature against your device's public key, and if it passes, you can log in.

Passwordless is an excellent solution for employees of an organization, who can be issued a trusted device when they join, and turn it in when they leave. If you've done back-office work for a bank or a hospital network, you've probably used passwordless authentication.

If you've used a "hard token" -- a physical cryptographic-key generator -- to log in to a job, you've used passwordless authentication. But if the hard token didn't require a PIN, it was only proof that you had something, not that you knew something or were something; and so you probably had to enter a password as well.

### Entra and Passwordless Authentication
Microsoft Entra supports three passwordless options:

#### Windows Hello for Business
Windows Hello for Business is built around a physical chip added to the device, the Trusted Platform Module (TPM), which stores a private key that not even the rest of the computer can access. Windows Hello for Business publishes the associated public key.

A user logs in to Windows Hello for Business with a PIN or a biometric. The PIN has its issues -- users might reuse PINs, or write them down, or leave them in a file where they can be hacked -- but it's useless without this particular device, so it's more secure than a password or MFA. The biometric option is exceptionally secure.

Neither the PIN nor the biometric ever leave the device. Their role is just to unlock the passkey, to pass EntraID's challenge and return the result.

Windows Hello for Business was designed to make [SSO](Azure-IAS-Identity-SSO) more convenient when using [Active Directory](Azure-IAS-IdentityTools-AD) and [Entra ID](Azure-IAS-IdentityTools-EntraID), provided that the user has a dedicated desktop or laptop with a TPM chip.

#### Microsoft Authenticator
Microsoft Authenticator is a secure app that runs on smartphones, and piggybacks to an extent on the smartphone's own login process. It turns [any BYOD smartphone](Azure-IAS-IdentityTools-EntraID-DeviceManagement) into a strong sign-in factor.

The user signs in by receiving a notification on their phone, matching a number displayed onscreen, and using a biometric signal (touch or face) or entering a PIN. The PIN carries the risk of reuse or of being written down somewhere, but the biometric signal option is extremely secure.

Microsoft Authenticator can be used for both MFA and passwordless sign-in.

#### FIDO2
"FIDO2" in casual conversation means a "hard token," a physical cryptographic-key generator. The user gets a key from it, and logs in with that, not having to enter a password: if they have the hard token, and they know the key it just generated, that's two factors, and you can log in.

But FIDO2 is also the standard security protocol that Windows Hello for Business and Microsoft Authenticator, along with many other security platforms, are running. It supports two types of device, roaming authenticators (hard tokens) and platform authenticators; the Trusted Platform Module chip, and the touch and face ID authenticators used on smartphones, are also FIDO2 implementations.

FIDO2 hard tokens, not running on phones or PCs, are the gold standard authenticator for high-security environments. In lower-security environments, it's common to issue hard tokens to administrators, sysadmins, software developers, and DevOps personnel, whose accounts could do a great deal of damage if hacked, while everyone else is free to use BYOD or Windows Hello.