Thunderbird's built-in CardDAV sync has evolved to a level, where it is no longer reasonable to keep and maintain my own sync code in TbSync/DAV.

TbSync/DAV is still doing the extended and simplified auto-discovery of available resources on the remote server (incl. iCloud resource lookup), but the actual synchronization of CalDAV and CardDAV resources is now managed by Thunderbird.

TbSync for Thunderbird 102 will refuse to sync any old TbSync-CardDAV address books and will ask you to deselect them (removing them from Thunderbird) and re-select them, to create native Thunderbird CardDAV address books.

There are a few features which Thunderbird is still lacking (for example contact group sync). Since Thunderbird now has a CardDAV driven address book, these features should be added to Thunderbird itself.