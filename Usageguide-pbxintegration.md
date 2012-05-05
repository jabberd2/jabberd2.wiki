jabberd create pipe /var/lib/jabberd/run/pbx 


>    START jid/resource [[priority ]status] [description]  - opens PBX resource session
>
>    STOP jid/resource [description]                       - closes PBX resource session
>
>    STATUS                                                - dumps list of currently open PBX sessions  (not implemented yet)


status: CHAT, ONLINE, DND, AWAY, XA

priority is integer between -128 and +127

examples:

    echo "START somebody@jabber.org/iPBX 1 DND Phone..." > /var/lib/jabberd/run/pbx
    echo "STOP somebody@jabber.org/iPBX end" > /var/lib/jabberd/run/pbx