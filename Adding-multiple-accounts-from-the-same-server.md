# Thunderbird 60

Thunderbird 60/Lightning is not able to open multiple connections to the same server authenticated with different users. TbSync can bypass this issue by internally adding the credentials directly to the URL (i.e.: `https://user:password@server.com`).

Open the advanced config options of Thunderbird and set

```
extensions.dav4tbsync.addCredentialsToUrl = true
```

to activate this behavior. You probably also need to set

```
network.cookie.cookieBehavior = 1
```

After changing these settings, please restart TB and disable and re-enable your TbSync account.

# Thunderbird 68

The general issue has been fixed in Thunderbird 68. Lightning now allows to set a username for each calendar and TbSync will use this, so setting up multiple accounts from the same server via TbSync should now "just work".

However, there might still be a corner case, if your service provider is not using unique resource urls. For example, if he returns the same (!) url for the personal calendar of all users:

```
https://hostname:443/WebDAV/cal/default/
```

In that case, Lightning will not allow to add the same calendar twice (even with different usernames). To get around that, you can enable the following option:

```
extensions.dav4tbsync.enforceUniqueCalendarUrls = true
```

TbSync will add a unique id to the end of the url. That option is currently only supported in [TbSync Beta](https://github.com/jobisoft/TbSync/wiki/Get-the-latest-TbSync-version#beta-release-channel).
