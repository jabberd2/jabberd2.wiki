jabberd create pipe /var/lib/jabberd/run/pbx 

[START|STOP] JID/Resource status description

    START create resource
    STOP destroy resource

status: CHAT, ONLINE, DND, AWAY, XA

examples:

    echo "START somebody@jabber.org/iPBX DND Phone..." > /var/lib/jabberd/run/pbx
    echo "STOP somebody@jabber.org/iPBX end" > /var/lib/jabberd/run/pbx