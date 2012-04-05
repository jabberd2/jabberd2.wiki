The proxy65 project is an external component (written on top of the Twisted Python library) that can be hooked up to existing Jabber/XMPP server to provide SOCKS5 Bytestreams functionality for file transfer between Jabber users, as specified in [XEP-0065](http://www.xmpp.org/extensions/xep-0065.html)

[ http://code.google.com/p/proxy65/]( http://code.google.com/p/proxy65/)


you must open port in firewall

iptables -I INPUT 1 -s  0.0.0.0/0 -d  0.0.0.0/0 -p tcp --dport 7777 -j ACCEPT