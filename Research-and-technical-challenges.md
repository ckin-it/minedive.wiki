## MIX networks and P2P features for anonymity
**minedive** networking is clearly inspired by onion routing and MIX networks to preserve users privacy and anonymity. Our goal was to find the simplest solution, but we are going to explore its limits by checking how malicious users could compromise the system, and eventually improve it.

[M. Goldschlag, David & G. Reed, Michael & Syverson, Paul. (1999). Onion Routing for Anonymous and Private Internet Connections. Communications of the ACM. 42. 10.1145/293411.293443.](https://www.onion-router.net/Publications/CACM-1999.pdf) 

[Dingledine, Roger & Mathewson, Nick & Syverson, Paul. (2004). Tor: The Second-Generation Onion Router. Paul Syverson. 13.] (https://www.onion-router.net/Publications/tor-design.pdf)

## Search algorithms in P2P networks
We are still evaluating how to address this issue in **minedive**, as of now search is sent to all L2 neighbours which provide local answers, then combined into the result window.

## Tackling churn
We are aware churn will create issue bot at network consistency level as well as at search results quality/consistency level. We are going to tackle it by further checking the interaction between server and peers, trying to find the ideal number of neighbours each peer should have at each network level and evaluating the opportunity and the best strategy for data replication between peers.  

## Interest based overlay
We would like to make **minedive** able to create "communities of anonymous users". In this perspective it is desirable to evaluate user's interest topics and try to answer search requests with results that are consistent with them. In this contest we should also address the "search bubble" issue, and check how to overcome it.

## Result feedback and consensus over results, comments


## Make profit out of browsing history without compromising anonymity and privacy 

 