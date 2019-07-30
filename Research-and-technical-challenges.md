## MIX networks and P2P features for anonymity
**minedive** networking is clearly inspired by onion routing and MIX networks to preserve users privacy and anonymity. Our goal was to find the simplest solution, but we are going to explore its limits by checking how malicious users could compromise the system, and eventually improve it.
We are aware that the current 1-hop strategy has shortcomings and we are going to advance on the topic.

[M. Goldschlag, David & G. Reed, Michael & Syverson, Paul. (1999). Onion Routing for Anonymous and Private Internet Connections. Communications of the ACM. 42. 10.1145/293411.293443.](https://www.onion-router.net/Publications/CACM-1999.pdf) 

[Dingledine, Roger & Mathewson, Nick & Syverson, Paul. (2004). Tor: The Second-Generation Onion Router. Paul Syverson. 13.](https://www.onion-router.net/Publications/tor-design.pdf)

## Search algorithms in P2P networks
We are still evaluating how to address this issue in **minedive**, as of now search is sent to all L2 neighbours which provide local answers, then combined into the result window.

## Tackling churn
We are aware churn will create issue both at network consistency level as well as at search results quality/consistency level. We are going to tackle it by further checking the interaction between server and peers, trying to find the ideal number of neighbours each peer should have at each network level and evaluating the opportunity and the best strategy for data replication between peers.
We plan to evaluate the impact of permanent support nodes (headless nodes we are going to evaluate if needed). We could consider also a strategy of "on need basis" headless nodes instantiation on the lines of:

[Efthymiopoulos, N., Christakidis, A., Giacomin, P., Denazis, S. and Koufopavlou, O., QoS-LiquidStream: Scalable monitoring and bandwidth control in P2P live streaming.](http://www.ict-vitalpp.upatras.gr/pdf/papers/QoS%20LiquidStream%20Scalable%20%20monitoring%20and%20bandwidth%20control%20in%20p2p%20live%20streaming.pdf)

## Interest based overlay
We would like to make **minedive** able to create "communities of anonymous users". In this perspective it is desirable to evaluate user's interest topics and try to answer search requests with results that are consistent with them. In this contest we should also address the "search bubble" issue, and check how to overcome it. Of course, privacy will stay still core.

## Result feedback and consensus over results, comments

Empowering users with (analytical) feedback on search results could vastly improve search results, especially with consensus on a community basis.
We are as well going to study how to store/manage distributed comments (verbose feedback) on URLs.

## Improve search results out of browsing history without compromising anonymity and privacy 

A user browsing history contains a load of information related to his topics of interest. 
Moreover, live access to web resources give us the chance to parse the content for keyword extraction without the need of crawling. 
Those are two interesting considerations and we need to explore further while preserving users privacy.