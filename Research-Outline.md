### Research

This document summarises the objectives of IRCLogParser:
1. Survey on usefulness of existing research results to OCC participants
1. Overlapping Communities, see [issue #142](https://github.com/prasadtalasila/IRCLogParser/issues/142).
1. Calculate conversation characteristics separately for new and experienced users (see [issue #195](https://github.com/prasadtalasila/IRCLogParser/issues/195))
1. Calculate conversation characteristics for most active and least active hours (see [issue #194](https://github.com/prasadtalasila/IRCLogParser/issues/194)).
1. Use statistical distribution to determine an automatic cutoff for the minimum number of words spoken by a user ([see issue #192](https://github.com/prasadtalasila/IRCLogParser/issues/192)).
1. Identification of hubs and experts
    1. Graph ( HITS )
    1. Text ( See keywords and overlap )
    1. Expertise identification using N-gram text mining analysis
1. Graph Motifs
1. MultiChannel Network Analysis
    1. Birth, growth and evolution of multiple channels with common users. A channel gives birth to another channel if a user of a channel starts a new channel.
    1. Multidimensional network analysis of all channels
    1. Merged network analysis of all channels
    1. Analysis and visualization using muxViz - [github](https://github.com/manlius/muxViz) and [website](http://muxviz.net/); 
    1. Clustering of evolving networks, see [survey](http://arxiv.org/abs/1401.3516)
1. Identifying conversations
    1. Include undirected Messages
    1. Identify multiparty conversations
1. Time Decaying Graphs
1. Topic/Opinion Propagation  
    * Ref: Publication by Prof. Niloy Ganguly
1. Stream processing - Incremental computation on newly added logs
    1. Graph addition
    1. Predictions on conversations, response times, potential experts.
    1. Customize results based on User interest query 
1. Melding of [Gource visualization](http://gource.io/) / [Logstalgia](http://logstalgia.io/) with time varying analysis
1. Proper conversation threads built from message logs    
    We are doing two approximations in the work.

    1. ignore undirected messages
    2. All directed message exchanges are bilateral communications
1. Use the signal processing concepts like convolution, auto-correlation, cross-correlation to identify time period of recurring phenomenon in communities.
1. Separate users in new comers and experienced participants. Now repeat the analysis separately for these two categories of users. Are the results any different? The answer to this question, would enhance / decrease the significance of the questions raised in the research paper.
1. Emotional classification of text. See example of stackoverflow [paper](https://arxiv.org/pdf/1708.03892.pdf) and [github code](https://github.com/collab-uniba/Emotion_and_Polarity_SO)
1. Improve **User Profile** using topic modeling    
    1. Use Latent Dirichlet Allocation (LDA) to create topics of a channel / multi-channels. See Python LDA tutorials - [1](https://medium.com/mlreview/topic-modeling-with-scikit-learn-e80d33668730), [2](https://www.analyticsvidhya.com/blog/2016/08/beginners-guide-to-topic-modeling-in-python/)    
    1. Use online LDA to perform stream computation. If needed, there is a distributed LDA as well.
    1. As of 2017, __autoencoders__ with customized loss functions is the state of the art way to perform loss modeling.

### Code Development
1. Profiling ( Memory and Time )
> Results come automatically for builds on the **benchmark** branch
2. Call Graphs
> Can use doxygen here. Should be updates automatically via travis
3. Benchmarking
> Results come automatically for builds on the **benchmark** branch
