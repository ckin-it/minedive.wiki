# Abstract


**minedive** is a browser extension aiming to allow users to search the web while preserving their anonymity.

**minedive** extensions connect (via WebRTC data channels) among them forming a 2 layers P2P network. The lower layer (L1) provides routing, the upper layer (L2) provides anonimous and encrypted communication among peers acting as a MIX network. This architecture guarantees that peers which know your IP address (L1) do not know what you are searching for (L2) and viceversa.

While a central (websocket) server is needed to find and connect with L1 peers, and to exchange keys with L2 peers, no search goes through it, the users could setup and operate their own websocket server (the code, as the one of the extension is opensource) and change it in the extensions.

Even disconnecting from the websocket server the peers keep working together.

Users can also configure the extensions to be limited in their interactions in a given community (identified by an opaque tag).

While currently all request are satisfied by letting L2 peers returning you results from the first google page, and this will stay as a fallback, the plan is to implement web crawling on peers, starting from keyword extraction on bookmarks and history with open ranking algorithms, being transparent with users on used techniques and open to suggestions.

# ToC

* [[Architecture]]
* [[Cryptography]]
* [[Websocket protocol]]
* [[L1 protocol]]
* [[L2 protocol]]
* [[Search engines]]
* [[Antimalware]]
* [[Overcoming extensions limitations]]
* [[URL keyword matching]]
* [[Adding search strategy]]
* [[Features]]
* [[Roadmap]]
* [[Related projects]]
* [[Relevant literature]]