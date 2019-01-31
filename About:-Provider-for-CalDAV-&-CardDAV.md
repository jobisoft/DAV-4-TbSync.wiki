This provider add-on adds CalDAV & CardDAV synchronization capabilities to TbSync.

![image](https://raw.githubusercontent.com/jobisoft/DAV-4-TbSync/master/screenshots/AddAccount.png)

Most CalDAV & CardDAV servers provide a discovery service, which allows to use just the plain server name (FQDN) like _cloud.server.com_ as server URL. TbSync will find all available calendars and address books and there is no need to know any specific URLs for individual address books or calendars. 

This provider also includes some pre-defined service profiles for easy setup of accounts of iCloud, Yahoo!, Fruux and others:
![](https://raw.githubusercontent.com/jobisoft/DAV-4-TbSync/master/screenshots/sercviceselection.png)

Note: This provider is not actually implementing the CalDAV protocol, but will add the found calendars to Lightning and let Lightning handle the sync.

