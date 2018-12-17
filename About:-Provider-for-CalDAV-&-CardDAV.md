This provider add-on adds CalDAV & CardDAV synchronization capabilities to TbSync.

![image](https://raw.githubusercontent.com/jobisoft/DAV-4-TbSync/master/screenshots/AddAccount.png)

Most CalDAV & CardDAV servers provide a discovery service, which allows to use just the plain server name (FQDN) like "cloud.server.com" as server URL. TbSync will find all available calendars and address books and there is no need to know any specific URLs for individual address books or calendars. If this does not work because your server does not provide the discovery service, you have to enter the full path to the dav server itself, like "cloud.server.com/SOGo/dav".

This provider also includes some pre-defined service profiles for easy setup of accounts of iCloud, Yahoo!, Fruux and others:
![](https://raw.githubusercontent.com/jobisoft/DAV-4-TbSync/master/screenshots/sercviceselection.png)

This provider is not actually implementing the CalDAV protocol, but will add the found calendars to lightning and let lightning handle the sync.

