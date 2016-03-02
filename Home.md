[[https://github.com/prasadtalasila/IRCLogParser/blob/master/kubuntu-devel_4_10_2013_conversation.png]]



# What is IRCLogParser?

In the field of social networking there exists a social structure which consists of various social actors (individuals, groups or organisations) along with the interactions between these actors. The social network perspective provides a complete set of methods for analyzing the observed entities, dynamics and patterns in a social structure. It marks the emergence of the field of social network analysis which is now one of the major paradigms in contemporary sociology, and is also employed in a number of other social and formal sciences. 


The objective of this project is to utilize social network analysis techniques to examine the relationships between actors on the Internet Relay Chat(IRC) social networking service. The IRCLogParser is an application that accepts IRC log files from different channels and parses them to analyse the principles of interaction between IRC users. Study of these interactions on different levels helps us in deriving the local and global communication patterns between users on different channels. Therefore, IRCLogParser draws its inspiration from various fields such as data mining, graph theory and inferential modeling in order to form predictive models that help in understanding certain intricate characteristics of a social network. This involves analyzing graphs with IRC users(nodes) and their connections(edges), to study the details about various network graph properties such as density, size, node centrality, degree, connectedness etc.



#IRC Log Analysis Techniques

This section consists of different analysis procedures that are used by our IRCLogParser for examining the user interactions from different IRC channels.

1) Heat Map


Heat Map of an IRC channel provides us with information about the total number of messages that were transmitted in a certain amount of time i.e. 30 minutes in our case. Hence, for a day we obtain 48 bins of 30 minutes each with each bin consisting of a number equal to the total messages transmitted between any pair of users on the channel in that time frame (30 mins). Heat Maps are very useful as they assist us in making predictions about the probability of a query being answered or a reply being sent during a particular time period of a day.

[[https://github.com/prasadtalasila/IRCLogParser/blob/master/heatmap.png]]

2) Aggregate and Temporal Graphs


This is a simple weighted directed graph with users as nodes and an directed edge between two users standing for the number of message sent from one user to another. The word 'aggregate' comes from the fact that this graph is for the whole year of a particular IRC channel. This graph also gives us information about the degree distribution of each node i.e the number of messages sent(out-degree) and received(in-degree) by a user. It also uses algorithms such as InfoMaps to detect the community of experts on an educational channel. Temporal Graphs are produced on a per-day basis and have edges between users for every message that is transmitted with the edge weight being the time at which the message was transmitted. This can be useful for analyzing the conversation and response time behaviors between two or more users.

[[https://github.com/prasadtalasila/IRCLogParser/blob/master/kubuntu-devel_1_6_2013_simpledirectedgraph.png]]

3) Sliding Window Graphs


These graphs are not fixed and the time from whoch to which we want the grpah can be decided through the IRCLogParser interface. ifferent from to times output different graphs. In other words the collection of all these graphs can be termed as the aggregate graph. These graphs are very useful for doing a per-day or a per-our analysis of the IRC chat logs.

4) Communication Activity Graph


These graphs are produced after assigning users different groups which are collection of those users that interact the most amongst each other. For example if a group has users A, B and C in it, then for every do infront of A it represents a message sent to either B or C. This provides a very ribust visualzation and tells us a lot more about the relationships between set of users and the strength of the relationship based on the number of dots between each user in a group.

5) Nickname Change Graph


This graph can be used to track the patterns in the nickname changes of users on an IRC channel and for tracking the same nicknames on different channels. This also helps in knowing about a users interests and his degree of activeness on a particular channel. 

[[https://github.com/prasadtalasila/IRCLogParser/blob/master/kubuntu-devel_1_2_2013_nickchanges.png]]

6) Statistical Distribtuions


6.1 Edge refresh time


This is the average of the difference between the response times in a conversation between two users


6.2 Conversation Refresh time


This is the time when one conversation ended between a pair of users and another began between the same user


6.3 Length of conversation


The length of time two users communicate with each other


#What Goals Can IRCLogParser Accomplish?

IRCLogParser aims to cover some of the most prevalent issues and topics in social networking. It can be used to track the community of experts on channels, form different types of graphs for making predictive models, track the nickname changes of users, and assign weights based on the activeness or response time of each user on a particular channel. 
