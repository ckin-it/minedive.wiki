In order to extract interesting keywords related to an URL we have to perform the following steps:

- get the URL content and interact with it (we may have it yet)
- extract readable text from the URL
- keyword extraction from text

# get the URL content

- content_scripts (that would allow to access content as rendered, how to tell apart "private" pages?)
- webRequest.onCompleted (unpractical for chunking reasons, how to tell apart "private" pages?)
- XMLHttpRequest response (background/idle, dropping credentials)

# extract readable text from an URL content

Extract a document we can analyze: remove HTML, handle iframes and JS?

[Mozilla readability library](https://github.com/mozilla/readability) TBT - Provides abstracts?

# keyword extraction from text

Identify a set of terms describing the document obtained.
With regards to literature:
- minimal linguist knowledge
- no domain knowledge (TBD?)
- we want to keep less state
- no iteration

[P. Turney. 1999. Learning to extract keyphrases from text. Technical report, National Research Council, Institute for Information Technology.](https://arxiv.org/pdf/cs/0212013.pdf)

[P. Turney. 2003. Coherent Keyphrase Extraction via Web Mining.](https://arxiv.org/pdf/cs/0308033.pdf)

[Hulth, A., 2003, July. Improved automatic keyword extraction given more linguistic knowledge. In Proceedings of the 2003 conference on Empirical methods in natural language processing (pp. 216-223). Association for Computational Linguistics.](https://www.aclweb.org/anthology/W03-1028)

[Matsuo, Y. and Ishizuka, M., 2004. Keyword extraction from a single document using word co-occurrence statistical information. International Journal on Artificial Intelligence Tools, 13(01), pp.157-169.](https://www.aaai.org/Papers/FLAIRS/2003/Flairs03-076.pdf)

[Mark Hall, Eibe Frank, Geoffrey Holmes, Bernhard Pfahringer, Peter Reutemann, and Ian H. Witten. 2009. The WEKA data mining software: an update. SIGKDD Explor. Newsl. 11, 1 (November 2009), 10-18. DOI=http://dx.doi.org/10.1145/1656274.1656278](https://www.researchgate.net/profile/Mark_Hall6/publication/221900777_The_WEKA_data_mining_software_An_update/links/09e41507f01ad2a029000000.pdf)

In addition, TextRank could be useful for keyword weighting:

[Mihalcea, R. and Tarau, P., 2004. Textrank: Bringing order into text. In Proceedings of the 2004 conference on empirical methods in natural language processing (pp. 404-411).](https://www.aclweb.org/anthology/W04-3252)
