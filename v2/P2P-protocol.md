This document describes messages exchanged by webRTC peers (nodes) of a minedive network.

See also [[Keys notation]]

All messages are serialized in JSON.

# Encrypted messages

## Encrypted message

- type: Type is always "enc"
- key: the Key is the base64 public key of the sender (spk0) and the Circuit ID
- tpk: TPK, Target Public Key, a base64 encoded public key of the target node (rpk0)
- nonce: Nonce, base64 encoded nonce
- ct: CT, base64 encoded Cypher Text

This message SHOULD be received directly from the owner of TPK which can decode the Cypher Text thanks to (spk0,rk0).
The Cypher Text once decoded shall reveal a "plain text message".
"enc" messages SHALL contain an actual message encrypted and enveloped in a forward message multiple times (think Onion Routing).

## Encrypted reply

- type: Type is always "encrep"
- key: the Key is the base64 public key of the sender of the answer (apk0)
- tpk: TPK, Target Public Key, a base64 encoded public key of the target node which created the circuit (cpk0) (the Circuit ID)
- nonce: Nonce, base64 encoded nonce
- ct: CT, base64 encoded Cypher Text

Being a reply this message SHALL be routed to the node that was initially forwarding the same Circuit ID.
"encrep" usually do no contain forward messages because the forwarding is enabled by the initial routing cache.
The cypher text will be decoded by the node which created the circuit thanks to (apk0,ck0).

# Plain Text messages

# connect message

- type: Type is always "connect"
- to: To, the TID of the node to which the receiving node shall connect
- ss: SS if present is the signaling server

# forward message

- type: Type is always "fwd2"
- to:	To, the TID of the node to which the message has to be forwarded
- ori: Ori is the forwarded message encoded in base64

Ori SHALL contain an "enc" message.

# search message

- type: Type is always "search"
- l: Lang is the language tag as per BCP_47
- q: Query is the query that is being submitted to the search engine
- text: Text is an array of strings used as padding (to conceal the real size of the message)

# response message

- type: Type is always "resp"
- l: Lang is the language tag as per BCP_47
- q: Query is the query that is being submitted to the search engine
- text: Text is an array of strings containg the URLs returned from the search engine

# test message

- type: Type is always "test"

this message is used to check the circuit building.

# test2 message

reply to "test" message.

- type: Type is always "test2"
