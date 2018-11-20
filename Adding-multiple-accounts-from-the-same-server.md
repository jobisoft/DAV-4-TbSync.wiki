Thunderbird has problems connecting to the same server authenticating with different users. TbSync can bypass this issue by adding the credentials directly to the URL (i.e. https://user:password@host.tld). 

Open the advanced config options of Thunderbird and set

*extensions.dav4tbsync.addCredentialsToUrl = true*

to activate this behavior. If this still does not work for you, also set

*network.cookie.cookieBehavior = 1*
