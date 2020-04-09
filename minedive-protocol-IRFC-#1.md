# minedive Protocol 2 - IRFC #1

## O1 demote the trust from the peer to the WSS server

There is no more a single WS (RIP William Shatner) server but:
- 1+ publishing servers (PS aka Patti Smith aka patty)
- 1+ signaling servers (SS aka Stanislav Smirnov aka stan)
- 1+ key exchange servers (KS aka Ken Shiro aka ken)
- 1+ exit nodes directory (END aka Eric Drew Feldman aka er)

## Enter the circuit

## Building a circuit, an overview

building a circuit is done in 3 steps:
1. Fernando Pessoa, get the first peer
2. Iggy Pop, chaining other intermediate peers
3. Edward Norton, finally get an exit node

### Fernando Pessoa, or get the first peer

1. a peer (Alice) connect to a Stan and get a tid message containing a transient id (TSSID1):

```
{
 type:"tid",
 tid:"BXNSl5DXYJ3Mg...",
}
```

TSSID1 is valid while Alice is connected to SS.

note: storing the offer SDP itself is to be evaluated: memory vs roundtrips

2. Alice connect to a Ken and get a tid message containing a transient id there (TKSID1)

```
{
 type:"tid",
 tid:"5IBhFQBTfjmL...",
}
```

TKSID1 is valid while Alice is connected to KS.

3. Alice send to Patty a read once message (ROM1) containing:
- a "trusted" SWIM reference (Someone Who Isn't Me), containing:
  - a trusted signaling server Stan
  - a transient id valid on Stan (TSSID)
- a trusted websocket server for Key Exchange (Ken)
- a transient id valid on Ken (TKSID)

```
{
 type:"pub",
 ss:"ws://stan.dive.ckin.it:6504",
 tssid:"BXNSl5DXYJ3Mg...",
 ks:"ws://ken.dive.ckin.it:6503",
 tksid:"5IBhFQBTfjmL...",
}
```

Alice MUST stay connected (and silent) until ROM1 is served to someone. Rationale: 
 - prevent Alice receiving its own messages
 - prevent DoS

When Alice disconnects the message will be considered invalid (how to do that and minimize DoS risks?)

4. Fernando Pessoa connects to Patty and get's Alice ROM1

5. Key exchange on Ken between Fernando and Alice:

Fernando sends to Ken (irrelevant if he was yet connected) TKSID1 (and stay connected):

```
{
  type:"key",
  target:"5IBhFQBTfjmL...",
  key:base64keyfernando,
}
```

Ken forward the message as it is to Alice, which replies (yes, the target is the same):

```
{
  type:"key",
  target:"5IBhFQBTfjmL...",
  key:base64keyalice,
}
```

Ken forward the message to Fernando, the Key exchange is completed, they can both disconnect and the transient id TKSID1 is forgotten.

Now Alice and Fernando should be able to exchange encrypted messages.

6. WebRTC connection between Fernando and Alice

Fernando sends to Stan:

```
{
  type:"offer",
  target:"BXNSl5DXYJ3Mg...",
  sdp:SDPoffer,
}
```

Stan forward it unaltered to Alice, which replies:

```
{
  type:"answer",
  target:"BXNSl5DXYJ3Mg...",
  sdp:SDPanswer,
}
```

Stan forwards it unaltered to Fernando.

Alice and Fernando can both disconnect from Stan and TSSID1 is forgotten.

Now Alice and Fernando should be connected directly.

7. Alice can now send encrypted messages to Fernando communicate directly with Bob and ask him a SWIM reference each time she needs. If Alice feels the intermediate steps are enough can start to use Bob for her searches.

### Iggy Pop, or chaining intermediate peers

in this step Larry Niven (last node) is the previous peer we connected, if that's the first Iggy Pop iteration Larry Niven is Fernando Pessoa.

1. Alice send to Larry Niven (this exchange is encrypted, maybe multiple times, we depict here the original information exchanged) a TSSID request:

```
{
  type:"tssidreq"
  tid:paddedwithzeros,
  ss:"",
  garbage:morepadding?,
}
```

Larry Niven connect to Stan in order to get a TSSID:

```
{
 type:"tid",
 tid:"AXNal5aXYJ3Mg...",
}
```

Larry packs it into a tssid message and it to Alice:

{
  type:"tssid"
  tid:"AXNal5aXYJ3Mg...",
  ss:"ws://stan.dive.ckin.it:6504",
}

2. Alice connect to a Ken and get a TKSID, as seen before.

3. Alice send to Patty a read once message (ROMx) as seen before.

4. Iggy Pop connects to Patty and get's Alice ROMx.

5. Key exchange on Ken between Iggy and Alice.

6. WebRTC connection between Iggy and Larry.


### Edward Norton, or get an exit node

in this step Larry Niven (last node) is the previous peer we connected, Larry Niven could be Fernando Pessoa, (or even Alice itself), but that do not seem a good idea.

1. Alice get a TSSID from Larry Niven

2. Alice connect to a Ken and get a TKSID, as seen before

3. Alice connect to a trusted END and send a (ROMx) like the ones on patty.

The "community string" and other isolation techniques can be implemented here.

END can implement specific policies to accept or not Edward Norton.

END forward the pub to Edward Norton.

4. Edward Norton connects to Patty and get's Alice ROM1

5. Key exchange on Ken between Edward and Alice

6. WebRTC connection between Edward and Larry


## Role of SSx

- provide temporary SWIM id to peers;
- allow handshakes based on SWIMs;

!!! Alice could perform a direct handshake with Bob so to deanonymize who will perform searches for her, but not the opposite.


## Role of KSx

- accept SWIM (or refuse in case of clash) to enable key exchange;
- exchange messages for key exchange;

## Role of PSx

FIFO rate limited read once message board
