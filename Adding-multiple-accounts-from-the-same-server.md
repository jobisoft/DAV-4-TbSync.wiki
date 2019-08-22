Thunderbird 60/Lightning is not able to open multiple connections to the same server authenticated with different users. TbSync can bypass this issue by internally adding the credentials directly to the URL (i.e.: https://user:password@server.com). 

Open the advanced config options of Thunderbird and set

*extensions.dav4tbsync.addCredentialsToUrl = true*

to activate this behavior. You probably also need to set

*network.cookie.cookieBehavior = 1*

After changing these settings, please restart TB and disable and re-enable your TbSync account.

**This has been fixed in Thunderbird 68!**