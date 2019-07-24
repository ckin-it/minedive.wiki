The L1 protocol, used for direct communication between peers knowing each other (after establishing a WebRTC data channel through server communication is used only for:

* heartbeat
* L2 publishing
* message routing

All following messages contains the "type" field.

# Heartbeat

the heartbeat and pinging is implemented by two messages:
* "ping" - the ping message contains the following fields:
    - "from" the peer pinging, NOT USED
    - "text" containing the current time in milliseconds

* "pong" - a message issued on ping reception, 
    - "from" the peer ponging, NOT USED
    - "text" the text contained in the "text" field in the corresponding "ping" message, useful to calculate roundtrip time

# L2 publishing

L2 publising is implemented by two messages:
* "getl2" - a request for more L2 peers, containing the following fields:
    - "from" the peer asking for more peers, NOT USED
* "l2" - a message pushing L2 peers, e.g. issued upon "getl2" reception, it contains the following fields:
    - "from" the gw pushing L2 peers, NOT USED
    - "l2" a list of L2 alias valid through the peer issuing the message

# Message routing is implemented by just one message:

* fwd - this message asks for routing an L2 message, it contains the following fields:
    - "from" OPTIONAL, NOT USED, the "name" of the issuing peer
    - "ori" OPTIONAL the L2 alias valid through the issuing peer of the message origin
    - "to" OPTIONAL the L2 alias valid through the receiving peer
    - "msg" the encrypted L2 message
