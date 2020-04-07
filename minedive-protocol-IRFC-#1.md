# minedive Protocol 2 - IRFC #1

## O1 demote the trust from the peer to the WSS server

There is no more a single WS (RIP William Shatner) server but:
- 1+ publishing servers (PS aka Patti Smith)
- 1+ signaling servers (SS aka Stanislav Smirnov)
- 1+ key exchange servers (KS aka Ken Shiro)

## Overview

1. a peer (Alice) publish on a publising server a message containing:
- a "trusted" SWIM reference (Someone Who Isn't Me)
- trusted websocket server for Key Exchange (KSx)
- an alias recognized by both (SWIM and KSx) of them

The SWIM reference is composed by a signaling server (SSx) and an alias ASSx recognized by SSx.

2. another peer (Bob) connect to PS and get the message.

SWIM can be either Alice itself or someone else (Sergei Eisenstein), without Bob knowing it.

3. Bob perform:

- a key exchange based on the ASSx alias on KSx
- a webrtc connection with SWIM through SSx

4. Alice can now communicate directly with Bob and ask him a SWIM reference each time she needs. If Alice feels the intermediate steps are enough can start to use Bob for her searches.

## Role of SSx

- provide temporary SWIM id to peers;
- allow handshakes based on SWIMs;

!!! Alice could perform a direct handshake with Bob so to deanonymize who will perform searches for her, but not the opposite.

## Role of KSx

- accept SWIM (or refuse in case of clash) to enable key exchange;
- exchange messages for key exchange;

## Role of PSx

FIFO rate limited read once message board
