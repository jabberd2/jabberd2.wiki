If you want build xmpp client for web - WebSockets support is your friend
Read this article https://blog.andyet.com/2014/10/30/websocket

Or directly RFC7395 https://tools.ietf.org/html/rfc7395

Configuration c2s.xml

`<!-- Enable WebSocket protocol support -->`
     `<!--`
     `<websocket/>`
     `-->`

Dependencies
* http-parser >= 2.0