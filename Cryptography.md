## L2 key exchange

### current model

WARNING: missing symmetric nonce differentiation, each nonce is used twice.

### tentative model (under scrutiny)

Gene Wilder (gateway) has asked peers to William Shatner (Websocket Server) a couple of times and got Alice (with alias Arlice) and Bob (with alias Brob).

Alice ask Gene Wilder for more L2 peers.

Gene Wilder send Alice Brob (with flag initiator), and sends also Arlice to Bob (without flag initiator).

Alice ask William Shatner key for (Brob, Gene Wilder) with flag initiator it gets:

    {alias: Brob, pk: B64_BrobK=, nonce: B64_BrobNONCE=}

William Shatner will increment Bob nonce.

Brob ask William Shatner key for (Arlice, Gene Wilder) without flag initiator it gets:

    {alias: Arlice, pk: B64_ArliceK=}

Alice (the initiator) when ready send a message to Brob containing a new key, encrypting it using Brob public key and the Nonce. If after a timeout Alice do not receive a response it will resend the message as it is.

Further messages will be encrypted with this secret key and an internal nonce (prefixed with i by Alice, and prefixed by n by Bob).

N.B. William Shatner needs to be able to tell Bob his key depleted nonces, after being the non initiator 2^24 times.
