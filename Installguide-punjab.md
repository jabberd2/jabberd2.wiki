PunJab is a HTTP jabber client interface. It is a BOSH connection manager that
allows persistent client connections to a XMPP server.

https://github.com/twonds/punjab

yum -y install python-twisted python-twisted-words python-twisted-web python-twisted-conch python-twisted-names

python setup.py install

twistd punjab

**NOTICE: new better way is use WebSockets - https://github.com/jabberd2/jabberd2/wiki/UsageGuide-WebSockets**