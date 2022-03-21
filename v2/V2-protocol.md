The minedive network is formed by:
- nodes
- services

A node announce itself by publishing a "long term" public static key demonstrating it has the corresponding private key.

The announce can be made on a websocket server.

(NOT WELL DEFINED) For the future we consider to leverage other nodes and even some websites with minedive RESTful API.

In order to reduce the number of malicious clients in order to publish a "long term" public static key on the websocket we will follow the following mechanism:

- node send a message with his public key (cpk0);
- server will reply with a public key (spk0), a nonce an encrypted (cpk0,sk0) containing a crypto puzzle;
- node send a message with his public key (cpk0) and the solution of the crypto puzzle encrypted with it;
- server will NOT reply about the success or failure;

replying with the correct puzzle solution shows both the node has know the corresponding private key (ck0) 

! The upcoming inability of browser extensions (manifest v3) to download and execute code cripples puzzles flexibility

All messages exchanged are serialized in JSON.

[[v2/Websocket-protocol]]