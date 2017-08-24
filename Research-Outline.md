### Research

This document summarises the objectives of IRCLogParser which will be completed from April 2017 - December 2017:
1. Overlapping Communities
2. Identification of hubs and experts
> 2a. Graph ( HITS )\
> 2b. Text ( See keywords and overlap )\
> 2c. Expertise identification using N-gram text mining analysis
3. Graph Motifs
4. MultiChannel Network Analysis
> 4a. Birth, growth and evolution of multiple channels with common users. A channel gives birth to another channel if a user of a channel starts a new channel.\
> 4b. Multidimensional network analysis of all channels\
> 4c. Merged network analysis of all channels\
> 4d. Analysis and visualization using muxViz - [github](https://github.com/manlius/muxViz) and [website](http://muxviz.net/); \
> 4e. Clustering of evolving networks, see [survey](http://arxiv.org/abs/1401.3516)
5. Identifying conversations
> 5a. Include undirected Messages\
> 5b. Identify multiparty conversations
6. Time Decaying Graphs
7. Topic/Opinion Propagation  
> Ref: Publication by Dr. Niloy Ganguly
8. Stream processing - Incremental computation on newly added logs
> 8a. Graph addition\
> 8b. Predictions on conversations, response times, potential experts.\
> 8c. Customize results based on User interest query 
9. Melding of [Gource visualization](http://gource.io/) / [Logstalgia](http://logstalgia.io/) with time varying analysis
10. Proper conversation threads built from message logs    
    We are doing two approximations in the work.

    1. ignore undirected messages
    2. All directed message exchanges are bilateral communications

    If we relax these assumptions, and have a clean bilateral / multi-party conversations built from logs, the results would be drastically different.


### Code Development
1. Profiling ( Memory and Time )
> Results come automatically for builds on the **benchmark** branch
2. Call Graphs
> Can use doxygen here. Should be updates automatically via travis
3. Benchmarking
> Results come automatically for builds on the **benchmark** branch
