
! DO NOT IMPLEMENT THIS. Go for v2 protocol.

The L2 protocol, used for secure anonymous communication between peers not directly connected (at least, not knowing it) implements the actual WEB search, hence the possible messages are just two:

* "search" - the web search performed:
    - "q" the keywords we are looking URLs relevant to
    - "l" the lang in which URLs ought to be

* "resp" - the response to the query:
    - "q" the original web search
    - "text" a list of (hopefully relevant) URLs 

# Caveats

This layer is currently lacking for a re-keying mechanism, so "only" 2^23 messages are allowed in a single session.