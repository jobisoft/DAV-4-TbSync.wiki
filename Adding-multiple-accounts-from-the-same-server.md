Thunderbird/Lightning is not able to open multiple connections to the same server authenticated with different users. TbSync can bypass this issue by internally adding the credentials directly to the URL (i.e.: https://user:password@server.com). 

Open the advanced config options of Thunderbird and set

*extensions.dav4tbsync.addCredentialsToUrl = true*

to activate this behavior. If this still does not work for you, also set

*network.cookie.cookieBehavior = 1*

After that restart TB and disable and re-enable your TbSync account.