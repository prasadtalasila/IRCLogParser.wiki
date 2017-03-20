## 29 Feb- 7 Feb 2016 ##


1) Clustering of Nicks for tracking Nick Changes
* Collapse known nick changes
* Cluster based on alphabets and sequence of characters


2) Communication Activity Graph for conversations in time-series format


3) Code for unified tracking of nicks


4) Restructure code base for autorun


5) Aggregate Graph
* Degree distribution on nodes
* Community detection - Infomaps


6) Keyword digest for each user over a random time period (validation for community detection)


7) One temporal graph in GEXF format for a channel (per day/ no. of days) to see the message exchanges


8) Statistical distributions for
* Edge Refresh Time
* Conversation Refresh Time
* Length of Conversation


9) Library versions of existing code base.


## 22 Feb - 29 Feb 2016 ##


1) Aggregate Graph for complete 2013 Logs


2) Sliding Window Graphs


3) Finding the statistical distribution of response time for every conversation i.e Mean of t2-t1 for conversations between A and B.

## 15 Feb - 22 Feb 2016 ##


1) One graph per channel per day (Multiple edge Directed Graphs with time as edge weight)


2) Store all nicks of one channel in txt file and identify user by userid.


3) Store message frequencies across all days into 48 bins of 30 mins each for every day (CSV file).


4) Plot simple weighted directed graph with no memory loss.


## 8 Feb - 15 Feb 2016 ##


1) Track all nick changes in one graph

2) Keep one node per person in conversation graph

3) Read same kind of files from the directory structure and dump daily graphs in file format channel_name/dd_mm_yyyy_conversation.png and _nick_changes.png


## 1 Feb - 8 Feb 2016 ##

u1 -----t1------>u2

1) Store join_time, departure_time, uname changes ={(u1,t1),(u2,t2),(u3,t3)......}, channel name.


2) Keep track of users and of the edges

3) Check out networkx and GEXF for plotting graphs in python.

## 25 Jan - 31 Jan 2016 ##

1) Go through programs such as Piespy, MIRCStats, ChatRelaters, helga-log-reader to make them read IRC chat logs and produce social network graphs.