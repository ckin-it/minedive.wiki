# minedive Protocol 2 - IRFC #1

## O1 demote the trust from the peer to the WSS server

There is no more a single WS (RIP William Shatner) server but:
- 1+ publishing servers (PS aka Patti Smith)
- 1+ signaling servers (SS aka Stanislav Smirnov)
- 1+ key exchange servers (KS aka Ken Shiro)

## Enter the circuit

## Building a circuit, an overview

building a circuit is done in 3 steps:
1. saram, get the first peer
2. shakti, chaining other peers
3. sehej, finally get an exit node

### saram, or get the first peer

1. a peer (Alice) connect to a Signaling Server (SS) and get a tid message containing a transient id (TSSID):

```
{
 type:"tid",
 tid:"BXNSl5DXYJ3Mg...",
}
```

TSSID is valid while Alice is connected to SS.

note: storing the offer SDP itself is to be evaluated: memory vs roundtrips

2. Alice connect to a Key exchange Server (KS) and get a tid message containing a transient id there (TKSID)

```
{
 type:"tid",
 tid:"5IBhFQBTfjmL...",
}
```

TKSID is valid while Alice is connected to KS.

3. Alice publish on a PS a read once message (ROM1) containing:
- a "trusted" SWIM reference (Someone Who Isn't Me), containing:
  - a trusted signaling server SSx
  - a transient id valid on SSx (TSSID)
- a trusted websocket server for Key Exchange (KSx)
- a transient id valid on KSx (TKSID)

```
{
 type:"pub",
 ss:"ws://stan.dive.ckin.it:6504",
 tssid:"BXNSl5DXYJ3Mg...",
 ks:"ws://ken.dive.ckin.it:6503",
 kssid:"5IBhFQBTfjmL...",
}
```

Alice MUST stay connected (and silent) until ROM1 is served to someone. Rationale: 
 - prevent Alice receiving its own messages
 - prevent DoS

When Alice disconnects the message will be considered invalid (how to do that and minimize DoS risks?)

4. another peer (Bob) connect to PS and get the message.

SWIM can be either Alice itself or someone else (Sergei Eisenstein), without Bob knowing it.

5. Bob perform:

- a key exchange based on the ASSx alias on KSx
- a webrtc connection with SWIM through SSx

6. Alice can now communicate directly with Bob and ask him a SWIM reference each time she needs. If Alice feels the intermediate steps are enough can start to use Bob for her searches.

### shakti, or chaining other peers


### sehej, or get an exit node



## Role of SSx

- provide temporary SWIM id to peers;
- allow handshakes based on SWIMs;

!!! Alice could perform a direct handshake with Bob so to deanonymize who will perform searches for her, but not the opposite.


## Role of KSx

- accept SWIM (or refuse in case of clash) to enable key exchange;
- exchange messages for key exchange;

## Role of PSx

FIFO rate limited read once message board
