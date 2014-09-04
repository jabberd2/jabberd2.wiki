If you want web presence like http://www.jabbim.com/services-status-icon.html

You can build it simply on presence 'status' table which is maintained by mod_status.

You just need to build a web frontend for this table.

You may also track presence non-local users. You need to enable 'webstatus' resource in your sm.xml and they need to add 'your.server/webstatus' contact to the roster.
