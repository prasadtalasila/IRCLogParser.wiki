### Research

This document summarises the objectives of IRCLogParser which will be completed from April 2017 - December 2017:
1. Survey on usefulness of existing research results to OCC participants
2. Overlapping Communities
3. Identification of hubs and experts
> 3a. Graph ( HITS )\
> 3b. Text ( See keywords and overlap )\
> 3c. Expertise identification using N-gram text mining analysis
4. Graph Motifs
5. MultiChannel Network Analysis
> 5a. Birth, growth and evolution of multiple channels with common users. A channel gives birth to another channel if a user of a channel starts a new channel.\
> 5b. Multidimensional network analysis of all channels\
> 5c. Merged network analysis of all channels\
> 5d. Analysis and visualization using muxViz - [github](https://github.com/manlius/muxViz) and [website](http://muxviz.net/); \
> 5e. Clustering of evolving networks, see [survey](http://arxiv.org/abs/1401.3516)
6. Identifying conversations
> 6a. Include undirected Messages\
> 6b. Identify multiparty conversations
7. Time Decaying Graphs
8. Topic/Opinion Propagation  
> Ref: Publication by Dr. Niloy Ganguly
9. Stream processing - Incremental computation on newly added logs
> 9a. Graph addition\
> 9b. Predictions on conversations, response times, potential experts.\
> 9c. Customize results based on User interest query 
10. Melding of [Gource visualization](http://gource.io/) / [Logstalgia](http://logstalgia.io/) with time varying analysis
11. Proper conversation threads built from message logs    
    We are doing two approximations in the work.

    1. ignore undirected messages
    2. All directed message exchanges are bilateral communications
12. Use the signal processing concepts like convolution, auto-correlation, cross-correlation to identify time period of recurring phenomenon in communities.
13. Separate users in new comers and experienced participants. Now repeat the analysis separately for these two categories of users. Are the results any different? The answer to this question, would enhance / decrease the significance of the questions raised in the research paper.
14. Emotional classification of text. See example of stackoverflow [paper](https://arxiv.org/pdf/1708.03892.pdf) and [github code](https://github.com/collab-uniba/Emotion_and_Polarity_SO)


### Code Development
1. Profiling ( Memory and Time )
> Results come automatically for builds on the **benchmark** branch
2. Call Graphs
> Can use doxygen here. Should be updates automatically via travis
3. Benchmarking
> Results come automatically for builds on the **benchmark** branch
