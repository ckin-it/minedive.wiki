
**minedive** currently leverages on the following protocols, serialized in JSON:

* [[Websocket protocol]]
* [[P2P protocol]]

A node build a circuit in the following steps:

- the node connect to a *mined* instance (_mined0_) via websocket getting a TID and publishing a "long" term public key
- the node generates a fresh couple of keys, the public key is used as Circuit ID
- the node asks _mined0_ for an exit node _exit0_ (a node capable of querying a search engine, e.g. a Browser)
- the node asks _mined0_ for a guard node _guard0_ (a browser or a *middlemine*, a node with good connectivity and STUNable), different from _exit0_
- the node asks _mined0_ for a bridge node _bridge0_ (currently the same as a guard node), different from _exit0_ and _guard0_
- the node gather keys for _guard0_ _exit0_ and _brige0_ from the *mined* instances indicated in the respective message
- the node connect to _guard0_ via signaling on the *mined* instance indicate the "guard" message
- the node send a connect message (encapsulate in an "enc") to _guard0_ to make it connect to _bridge0_ (via a "connect" message)
- _guard0_ sees for the first time the CircuitID so keep as a reply route for the given CircuitID the node
- the node send a connect message (encapsulate in "enc", a "fwd" and another "enc") to _bridge0_ to make it connect to _exit0_
- _bridge0_ sees for the first time the CircuitID so keep as a reply route for the given CircuitID _guard0_
- the node send a "test" message (fully encapsulated)
- _exit0_ sees for the first time the CircuitID so keep as a reply route for the given CircuitID _bridge0_
- _exit0_ send back to the circuit a "test2" message
- the circuit is built

[[Cryptography]] is implemented on nacl so uses Curve25519, XSalsa20 and Poly1305 to encrypt and authenticate
messages. The length of messages is not hidden.

Out of curiosity (or reference) you can check the old v1 protocol (deprecated):

* [[v1-Websocket protocol]]
* [[v1-L1 protocol]]
* [[v1-L2 protocol]]
