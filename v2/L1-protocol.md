This document describes messages exchanged by webRTC peers (nodes) of a minedive network.

All messages are serialized in JSON.

All messages are in the form:

# forward message

- t: (type) "fwd"
- k: (key) a base64 encoded 32 byte public key (spk0)
- r: (receiver public key) a base64 encoded 32 byte public key (rpk0)
- n: (nonce) a base64 encoded 24 bytes nonce (n)
- e: (encrypted payload) base64 encoded ecrypted (spk0, rk0, n) payload
- p: (padding) variable lenght data to discard (omit if empty)

the decrypted payload can contain any kind of message presented here.

# peer exchange message

# search peer message

# peer found message

# search message

# results message

# signaling messages

- t: (type) "offer" or "answer"
- k: (key) a base64 encoded 32 byte public key (spk0)
- r: (receiver public key) a base64 encoded 32 byte public key (rpk0)
- n: (nonce) a base64 encoded 24 bytes nonce (n)
- e: (encrypted SDP) a base64 encoded encrypted (spk0, rk0, n) SDP (see SDP example)


