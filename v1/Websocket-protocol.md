PLEASE IGNORE THIS OUTDATED SPECIFICATION.

Communication between the extension and the Websocket server is minimal.

Objectives:

* forming the P2P L1 network
* enabling WebRTC data channel between nodes
* allowing nodes to get L2 public keys
* NOT IMPLEMENTED YET: allowing nodes to rekey (after nonce depletion) [ ]
* NOT IMPLEMENTED YET: unique ID negotiation

# peer to server messages

## gettid

- d0: a base64 encoded public key

## getkey

- d0: an alias decodable only knowing the gw
- d1: the gateway name

answer:

- type: key
- d0: the same alias
- d1: the key

## getpeers

Server to Peer messages:

* username - this message is currently just logged by the Peer
* key - reply to "getkey" message, it contains the fields:
    - "alias" containing the alias of the L2 peer for which we asked the key
    - "key" the Public key for the L2 peer identified by "alias"

* alias - NOT USED
* offer - the WebRTC data channel offer, it is used to initiate the direct connection, relied from another peer, it contains the following fields:
    - "name" the peer issuing the offer
    - "target" the peer receiveing the offer (could be stripped)
    - "sdp" session description protocol [RFC4566] containing Interactive Connectivity Establishment (ICE) candidates [RFC5245] for the issuing peer, a list of possible ways (IP/ports) to directly connect to it, see SDP example

* answer - the WebRTC data channel answer to offer, relied from another peer, it contains the following fields:
    - "name" the peer issuing the answer, receiving the offer
    - "target" the peer receiveing the answer, this peer (could be stripped)
    - "sdp" session description protocol [RFC4566] containing Interactive Connectivity Establishment (ICE) candidates [RFC5245] compatible with the SDP issued by the target

* message - allowing relying messages from a specific peer, currently unused
* rejectedusername - this message is currently just logged by the Peer
* userlist - this message is issued as a reply to "getpeers". In the field "users" contains a list of users (currently 1) in the following format:
    - "name" the peer username
    - "alias" the peer alias with which the receiver will use with L2 peers
    - "contact", 1 if the receiver is supposed to issue the direct connection offer, 0 otherwise

Unused fields:
* "date"

Peer to Server messages (all messages contains the "type" field, omitted in description):

* message - NOT USED allowing messages to a specific peer, currently unused
* getkey - message to ask for an L2 peer key, it contains the following fields:
    - "pk" currently not used, as the key is the same given during registration
    - "alias" an L2 alias for the peer we are asking the key for
    - "gw" the L1 name for peer which will relay messages to the L2 peer (needed to decrypt the alias by the server)
* getalias - NOT USED ask a valid L2 alias for an L1 peer we have in list
* getpeers - this message allows the Peer to ask for peers to which connect, all fields are unused.
* username - registration message, this message allows the Peer to present itself, upon reception of this message the Server create and initialize the peer entry, the message contains the following fields:
    - "name" the desired username, an alpahnumeric string of 10 characters (0.8*10e18 possible combinations)
    - "pk" the Peer public key 32 bytes encoded in base64

All Peer to Server messages contain the following currently unused fields:
* "date" epoch date of the message (currently unused)
* "id" a numeric id constant for the user (currently unused)
* "name" unused beside in "username"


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
