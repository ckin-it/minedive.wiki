# websocket key registration messages

## hello

- t: (type) "hello"
- k: (key) a base64 encoded 32 byte public key (cpk0)

## puzzle

- t: (type) "puzzle"
- k: (key) a base64 encoded 32 bytes public key (spk0)
- n: (nonce) a base64 encoded 24 bytes nonce (n)
- p: (payload) a crypto puzzle (see [[Puzzles]]) contained in a base64 encoded encrypted message (sk0, cpk0, n)

## solution

- t: (type) "solution"
- k: (key) a base64 encoded 32 byte public key (cpk0)
- n: (nonce) a base64 encoded 24 bytes nonce (n)
- p: (payload) the crypto puzzle solution (see [[Puzzles]]) contained in a base64 encoded encrypted message (ck0, spk0, n)
- f: (flags) a string contaning the following characters: "e" (for exit node)
- t: (tags) NOT IMPLEMENTED YET

# websocket announce



# websocket signaling

those messages are forwarded as they are from the sender to the receiver.

## offer

- type: "offer"
- from: sender temporaryID
- to: receiver temporaryID
- SDP: see SDP example

## answer

- type: "offer"
- from: sender temporaryID
- to: receiver temporaryID
- SDP: see SDP example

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
