
All messages exchanged are serialized in JSON.

# key registration messages

## hello (node to server)

- t: (type) "hello"
- k: (key) a base64 encoded 32 byte public key (cpk0)

## puzzle (server to node)

- t: (type) "puzzle"
- k: (key) a base64 encoded 32 bytes public key (spk0)
- n: (nonce) a base64 encoded 24 bytes nonce (n)
- p: (payload) a crypto puzzle (see [[Puzzles]]) contained in a base64 encoded encrypted message (sk0, cpk0, n)

## solution (node to server)

- t: (type) "solution"
- k: (key) a base64 encoded 32 byte public key (cpk0)
- n: (nonce) a base64 encoded 24 bytes nonce (n)
- p: (payload) the crypto puzzle solution (see [[Puzzles]]) contained in a base64 encoded encrypted message (ck0, spk0, n)
- f: (flags) a string contaning the following characters: "e" (for exit node)
- t: (tags) NOT IMPLEMENTED YET

nodes with wrong solutions SHALL be not informed and SHALL be kept connected while minimizing memory allocated to them.

## announce (server to node)

this message is sent periodically from the server to nodes

- t: (type) "announce"
- l: (list) a list of nodes that provided a good solution to the puzzle.

the period between announces SHALL not be fixed.
A node can decide to disconnect from the server at any time. 
The key SHALL be considered valid and announced after the disconnection as it could be used in communication between nodes.

### nodes

- k: (key) a base64 encoded 32 byte public key (cpk0)
- f: (flags) a string contaning the following characters: "e" (for exit node)
- (tags) NOT IMPLEMENTED YET

# websocket signaling

Those messages are forwarded as they are from the sender to the receiver.
Nodes can use the "long term" key they published or a new ephemeral ID (in that case we )

## offer (node A to server to node B)

- t: (type) "offer"
- s: (sender) node A temporaryID (apk0)
- r: (receiver) node B temporaryID (bpk0)
- n: (nonce) a base64 encoded 24 bytes nonce (n)
- e: (encrypted SDP) a base64 encoded encrypted (apk0, bk0, n) SDP (see SDP example) 

## answer (node A to server to node B)

- t: (type) "offer"
- s: (sender) node A temporaryID 
- r: (receiver) node B temporaryID
- n: (nonce) a base64 encoded 24 bytes nonce (n)
- e: (encrypted SDP) a base64 encoded encrypted (apk0, bk0, n) SDP (see SDP example) 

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
