
All messages exchanged are serialized in JSON.

See also [[Keys notation]]

# key registration and discovery messages

## gettid (node to server)

- t: (type) "gettid" 
- D0: (register 0) key: contains a public key with which the node can be contacted, encoded in base64
- D1: (register 1) description: contains a list of characters describing the node (e for exit, g for guard)

(DISCUSS: most probably this message will be became "hello" in next protocol iteration)

## tid (server to node)

this message is sent to a node in response to "gettid"

- t: (type) "tid" 
- D0: (register 0) tid: temporary ID, this is a string allowing to identify a node

## pubk (node to server)

- t: (type) "pubk" 
- D0: (register 0) key: contains a public key with which the node can be contacted, encoded in base64

this message is used from the node to refresh their keys

(note: TOFIX the key from "gettid" is not currently published by mined so a "pubk" is necessary)

## getguard (node to server)

- t: (type) "getguard" 

## guard (server to node)

this is the response to "getguard"

- t: (type) "guard" 
- D0: (register 0) tid: temporary ID of a node that can be used as guard
- D1: (register 1) URL of the server which MUST be used for getting the publick key if the node (if empty the current server can be used)
- D2: (register 2) URL of the server which MUST be used for signaling (if empty the current server can be used)

## getbridge (node to server)

- t: (type) "getbridge" 

## bridge (server to node)

this is the response to "getbridge"

- t: (type) "bridge" 
- D0: (register 0) tid: temporary ID of a node that can be used as bridge
- D1: (register 1) URL of the server which MUST be used for getting the publick key if the node (if empty the current server can be used)

## getexit (node to server)

- t: (type) "getexit" 

## exit (server to node)

this is the response to "getexit"

- t: (type) "exit" 
- D0: (register 0) tid: temporary ID of a node that can be used as exit
- D1: (register 1) URL of the server which MUST be used for getting the publick key if the node (if empty the current server can be used)

## getk (node to server)

- t: (type) "getk"
- D0: (register 0) tid of the node of which we want the key

## k (server to node)

this is the response to "getk"

- t: (type) "k"
- D0: (register 0) key: contains a public key with which the node in the "getk" message can be contacted, encoded in base64
- D1: (register 1) tid of the node of which we want the key

(TOFIX: D1 not present currently)

## ping (node to server)

this message is used mainly to keep-alive the connection between node and server.

- t: (type) "ping"
- D0: (register 0) data: it might be used with serialized time in order to establish latency.

## pong (server to node)

this is the response to "ping"

- t: (type) "pong"
- D0: (register 0) data: the same data received in the ping message

# websocket signaling

Those messages are forwarded as they are from the sender to the receiver.

## offer (node A to server to node B)

- t: (type) "offer"
- D0: (register 0) tid of the offering node
- D1: (register 1) tid of the target node
- D2: (register 2) SDP

## answer (node A to server to node B)

- t: (type) "offer"
- D0: (register 0) tid of the answering node
- D1: (register 1) tid of the target node
- D2: (register 2) SDP

## SDP example

    v=0
    o=- 6863925890135693613 2 IN IP4 127.0.0.1
    s=-
    t=0 0
    a=group:BUNDLE 0
    a=msid-semantic: WMS
    m=application 39574 DTLS/SCTP 5000
    c=IN IP4 192.168.1.162
    b=AS:30
    a=candidate:2532078963 1 udp 2122260223 192.168.1.162 39574 typ host generation 0 network-id 1 network-cost 50
    a=candidate:1761130343 1 udp 2122194687 192.168.2.253 51825 typ host generation 0 network-id 2
    a=ice-ufrag:MeeS
    a=ice-pwd:GS5pzVW3QPAXXJlH5jNBMRKI
    a=ice-options:trickle
    a=fingerprint:sha-256 10:06:7B:C3:50:24:E4:A1:8C:0D:D4:FA:4F:D3:64:69:22:22:52:FE:5D:FD:50:9A:13:CF:95:BD:C1:6C:9A:84
    a=setup:active
    a=mid:0
    a=sctpmap:5000 webrtc-datachannel 1024
