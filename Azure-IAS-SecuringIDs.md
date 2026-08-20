# Securing Identity
In addition to [creating and maintaining identities](Azure-IAS-IdentityTools), you'll need to secure them: to find ways to let the identity's owner in, while not letting in anyone else, and not burdening the identity's owner too badly.

[Authentication Methods](Azure-IAS-SecuringIDs-AuthMethods) range from a simple username and password to all sorts of innovative ways of logging in.

[Azure Conditional Access](Azure-IAS-ConditionalAccess) looks at out-of-band information. If someone tries to get in, and presents the right credentials, but is presenting them from the wrong country, or at a time when the user is probably asleep, or when the user is already logged in, or when some other suspicious factor is present, they'll be kept out.

You've probably run afoul of a Conditional Access system that was made a little too demanding, but you've probably been protected by one that was working as intended.