### Is Phinix compatible with Phi servers?  
*No*. Phinix uses a completely different backend to Phi, so you cannot connect to Phi servers with Phinix and vice-versa.

### Can I run both Phinix and Phi at the same time?  
*Yes*, they won't overlap or cause any issues with each other.

### How do you colour/format text?  
The [Unity docs](https://docs.unity3d.com/Manual/StyledText.html) cover how you can do that with simple markup. (The size tag is disabled for everyone's sanity)

### What is the server address?  
The default server address is `phinix.chat` on port `16200` which is based in Sydney, Australia.  
There is also `eu.phinix.chat` on port `16200` which is based in the UK.  
We keep an up-to-date list in the [official Discord server](https://discord.gg/d4Y5xks)'s `#welcome` channel

### Can I set up my own server?  
*Of course!* Check out the [wiki page](https://github.com/PhinixTeam/Phinix/wiki/Hosting-a-server) for instructions on how to set one up yourself. We still recommend using a public server for a more interesting experience, but you're free to do what you want.

### Help! Phinix is broken!
Check out the [troubleshooting wiki page]() and see if your issue is in there. If nothing in there helps, then there are a few other ways you can get some assistance:
1. Send us a message in the [official Phi/Phinix Discord](https://discord.gg/d4Y5xks) (Usually resolved within the day)
2. Lodge a bug report directly through the [GitHub issue tracker](https://github.com/PhinixTeam/Phinix/issues) (Easy to track!)
3. Lodge an anonymous report through [GitReports](https://gitreports.com/issue/thomotron/Phinix) (If you don't have a GitHub account)

### What stage is Phinix currently in?  
The mod is currently released as an alpha version. Anything and everything is subject to change and new features are actively being worked on.

### Why are you rewriting Phi instead of updating it?  
Due to the way the code was laid out, we decided it was easier to start from scratch rather than try to add our own features and fixes in. Specifically it was due to massive security holes with the way it moved data around. It was actively exploited twice in mid-2018; first when a spambot flooded people with chat messages and item trades they couldn't block, and second when the server was wiped and replaced with a picture of a [Sulpur-crested Cockatoo](https://en.wikipedia.org/wiki/Sulphur-crested_cockatoo) through the use of the Phi API.