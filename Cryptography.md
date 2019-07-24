## L2 Aliases

When Alice asks William Shatner (Websocket Server) for more peers, she get the name of such new peers and as well an alias.

Such alias is implemented by encoding in BASE64 the concatenation of a nonce and encryption(username, secret key associated to Alice, nonce).

Such alias means "Bob trough Alice" and it needs the following properties:
* any peer other than Alice and William Shatner should not be able to reverse to a username

## L2 key exchange

### current model

WARNING: missing nonce differentiation, each nonce is used twice.

### tentative model (under scrutiny)

Gene Wilder (gateway) has asked peers to William Shatner (Websocket Server) a couple of times and got Alice (with alias Aquaman) and Bob (with alias Batman).

Alice asks Gene Wilder for more L2 peers.

Gene Wilder sends Batman to Alice (with flag initiator), and sends also Aquaman to Bob (without flag initiator).

Alice asks William Shatner key for (Batman, Gene Wilder) with flag initiator it gets:

    {alias: Batman, pk: B64_BobK=, nonce: B64_BobNONCE=}

William Shatner will increment Bob nonce.

Bob asks William Shatner key for (Aquaman, Gene Wilder) without flag initiator it gets:

    {alias: Aquaman, pk: B64_AliceK=}

Alice (the initiator) when ready sends a message to Bob (which she knows as Batman) containing a new key, via Gene Wilder, encrypting it using Bob public key and the Nonce. If after a timeout Alice do not receive a response it will resend the message as it is.

Further messages will be encrypted with this secret key and an internal nonce (prefixed with i by Alice, and prefixed by n by Bob).

N.B. William Shatner needs to be able to tell Bob his key depleted nonces, after being the non initiator 2^24 times.
