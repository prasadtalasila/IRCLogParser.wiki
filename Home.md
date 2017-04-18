[[https://raw.githubusercontent.com/wiki/prasadtalasila/IRCLogParser/sample_images/kubuntu-devel_4_10_2013_conversation.png]]



# What is IRCLogParser?

In the field of social networking there exists a social structure which consists of various social actors (individuals, groups or organisations) along with the interactions between these actors. The social network perspective provides a complete set of methods for analyzing the observed entities, dynamics and patterns in a social structure. It marks the emergence of the field of social network analysis which is now one of the major paradigms in contemporary sociology, and is also employed in a number of other social and formal sciences. 


The objective of this project is to utilize social network analysis techniques to examine the relationships between actors on the Internet Relay Chat(IRC) social networking service. The IRCLogParser is an application that accepts IRC log files from different channels and parses them to analyse the principles of interaction between IRC users. Study of these interactions on different levels helps us in deriving the local and global communication patterns between users on different channels. Therefore, IRCLogParser draws its inspiration from various fields such as data mining, graph theory and inferential modeling in order to form predictive models that help in understanding certain intricate characteristics of a social network. This involves analyzing graphs with IRC users(nodes) and their connections(edges), to study the details about various network graph properties such as density, size, node centrality, degree, connectedness etc.



# IRC Log Analysis Techniques

This section consists of different analysis procedures that are used by our IRCLogParser for examining the user interactions from different IRC channels.

#### HeatMap


Heat Map of an IRC channel provides us with information about the total number of messages that were transmitted in a certain amount of time i.e. 30 minutes in our case. Hence, for a day we obtain 48 bins of 30 minutes each with each bin consisting of a number equal to the total messages transmitted between any pair of users on the channel in that time frame (30 mins). Heat Maps are very useful as they assist us in making predictions about the probability of a query being answered or a reply being sent during a particular time period of a day.

<img src="https://raw.githubusercontent.com/wiki/prasadtalasila/IRCLogParser/sample_images/imageedit_4_4579944234.png" width="400">
1 Jan 2013, #kubuntu-devel Heatmap
<img src="https://raw.githubusercontent.com/wiki/prasadtalasila/IRCLogParser/sample_images/imageedit_2_6612163044.png" width="400">
2 Jan 2013, #kubuntu-devel Heatmap

#### Aggregate and Temporal Graphs


These are simple-weighted directed graphs with IRC channel users drawn as nodes and a directed edge drawn between two users symbolizing the number of message sent from a user to another. The graph is 'aggregate' as it can be drawn and analysed for a whole year. Aggregate graphs give us facts and figures about the degree distribution of each node i.e the number of messages sent(out-degree) and received(in-degree) by a user, and they can also use algorithms such as InfoMaps to detect the community of experts on an educational channel. On the other hand, temporal graphs are produced on a per-day basis and have edges between users for every message being transmitted with the edge weight being equal to time at which the message was transmitted. This can be useful for analyzing the conversation and response time behaviors between two or more users on any IRC channel.

[[https://raw.githubusercontent.com/wiki/prasadtalasila/IRCLogParser/sample_images/Gephifullyear_image.png]]

#### Sliding Window Graphs


These graphs are not fixed or bound by time frames and can be produced for any time period. We just need to specify that time period through the IRCLogParser interface. We can thus say that the union of all Sliding Window Graphs for a particular year can be termed as an Aggregate Graph. These graphs are very useful for performing per-day or per-hour analysis of the IRC chat logs.

#### Communication Activity Graph


These graphs are produced after assigning users to different groups that are basically just collections of users that interact the most among each other on a channel. If a group has users A, B and C in it, then every dot in front of A represents a message sent to either B or C. This provides a very robust and clear visualization of the IRC social network and tells us a lot about the strengths of relationship between different users on a channels.

#### Nickname Change Graph


This graph can be used to track the patterns of the nickname changes of various different users on an IRC channel. It also records the nicknames of the same users active on different channels. These graphs are useful for gauging a particular user's interests and his degree of activeness on a particular channel. 

[[https://raw.githubusercontent.com/wiki/prasadtalasila/IRCLogParser/sample_images/kubuntu-devel_1_2_2013_nickchanges.png]]



# What Goals Can IRCLogParser Accomplish?

IRCLogParser aims to cover some of the most prevalent issues and topics in social networking. It can be used to track the community of experts on channels, form different types of graphs for making predictive models, track the nickname changes of users, assign weights based on the activeness or response times for each user amongst various other activities.

#### Evolution of a channel through Time lapse


We use the dynamic graphs feature obtained from Gephi (https://gephi.org/). Gephi can read various different graph formats like CSV, Spreadsheet, GraphML, GDF, GML, Pajek etc. We input graph information using the Spreadsheet format into Gephi. The Spreadsheet must contain both node and edge characteristics which is written using a python program.For nodes the columns are ID, Label, Date start, Date end. For edges the columns are From, To, Date start, Date end. The start and end times are in datetime format and can be merged together to create the time interval for our time lapse. The nodes are fixed for a particular time interval, e.g a month and are organised in a circular layout. The edges appear when a message is sent in the IRC channel, parsed using the IRC log files. The edges that appear on a particular day stay till the end of the day.

<img src="https://raw.githubusercontent.com/wiki/prasadtalasila/IRCLogParser/sample_images/Timelapse1.png" width="400">
                                                   Time lapse [29-March-2013 04:05:00] 
<img src="https://raw.githubusercontent.com/wiki/prasadtalasila/IRCLogParser/sample_images/Timelapse2.png" width="400">
                                                   Time lapse [29-March-2013 04:06:00]


The evolution techniques for analyzing the IRC social networks are depicted in the figure below. Out of these, we utilize the time lapse for aggregate graph as mentioned above.

[[https://raw.githubusercontent.com/wiki/prasadtalasila/IRCLogParser/sample_images/imageedit_2_4278966784.png]]




#### Interest of a user


IRCLogParser has the ability to parse log files of various channels in a directory structure and map a user with the channels he was present on. This helps us in identifying the interest base of users and further predicting their availability on particular channels. It can also give us information about the probability of a user being on certain channels over other ones.
[[https://raw.githubusercontent.com/wiki/prasadtalasila/IRCLogParser/sample_images/8_rafael_channels-of-nick-graph.png]]

User named Rafael was on these 8 channels for the Month of January, 2013.





#### Community Structure


In the study of complex networks, a network is said to have community structure if the nodes of the network can be easily grouped into sets of nodes such that each set of nodes is densely connected internally. This implies that the network divides naturally into groups of nodes with dense connections internally and sparser connections between groups. The more general definition is based on the principle that pairs of nodes are more likely to be connected if they are both members of the same community(ies), and less likely to be connected if they do not share communities.

We deduce the community structure for IRC channel communications using the Infomaps community detection algorithm. (http://www.mapequation.org/code.html)

Infomap optimizes the map equation, which exploits the information-theoretic duality between the problem of compressing data, and the problem of detecting and extracting significant patterns or structures within those data. Specifically, the map equation is a flow-based method and operates on dynamics on the network. The hierarchical map equation measures the per-step average code length necessary to describe a random walker's movements on a network, given a hierarchical network partition.


Infomaps takes pajek format (http://www.mapequation.org/code.html#Pajek-format) files as input and outputs a .tree file (http://www.mapequation.org/code.html#Tree-format) for analysis. 
The pajek files are produced using a python program which reads the IRC log files and uses python-igraph's write_pajek function to do the required. The resulting hierarchy corresponds to the best hierarchical partition (shortest description length) of the attempts.

#### Ego-centric network of users


#### Statistical (Activity) graphs of users and channels


The statistical information for users are their indegree and outdegree. This characteristic gives excellent information about the contribution of a user on a channel. For e.g a user with a constantly high indegree on a ubuntu doubt solving channel can be one with a good level of expertise who gets a lot of questions for newbies, on the other hand one with a high outdegree can be a user with a lot of doubts to be solved. The change in a users degree distribution over time can give us important information about his behaviour specifically his interest and channel contribution. Also, we can observe some users with initially a higher outdegree to later have a higher indegree over a year span which demonstrates the increase in proficiency of that user from a beginner to a expert.


Statistics for the users is different from the ones involved for analyzing a channel behaviour. These include-

1. **HeatMap**, mentioned above.

2. **Response time(RT)** - This refers to the response time of a message i.e. the best guess for the time at which one can expect a reply for his/her message.

3. **Conversation Length(CL)** - The length of time for which two users communicate i.e. if a message is not replied to within RT, then it is considered as a part of another conversation.

4. **Conversation Refresh time(CRT)** - For a pair of users, this refers to the time when one conversation ends and another one starts.

5. **Multidimensional Analysis of (1) to (5)**
We extend our aforementioned analysis to all the ubuntu channels for 2009-2014.

# Procedure for  Graph Generation

The heatmaps, conversation parameter plots and  node degree distribution graphs are all generated using **Plotly**.

1. Plotly accepts csv files as input and generates plots after providing users with a wide range of graph properties and traces to choose from. These include axes, legend, plot attributes such as width, font, color, size, range, lines, ticks, layouts etc.
To obtain our plots we utilize the plotly web application hosted at - https://plot.ly/ssu/#
This application comes with an easy-to-use GUI such that every graph feature can be implemented with a simple click of a button. For using the plotly API with different languages refer to - https://plot.ly/api/
To observe the different types of plots which plotly can generate with python, refer to - https://plot.ly/python/

2. For generating the 48 message-bin Heatmap we run a method called *createMessageNumberBinsCSV()* to produce a message-bin CSV file. This file is uploaded to plotly which outputs the required Heatmap. Similarly the adjacency matrix heatmaps are obtained using the csv files generated from the *implementWithIgraphs()* method.

3. The plots for the conversation parameters(RT, CL and CRT) are made by feeding plotly with the csv files generated  from the *findResponseTime()* and *findConvLength_ConvRefreshTime()* functions respectively. For creating plots for different channels we can simply change the channel_name variable in TestingScript.py.

4. The community detection figure is obtained using Gephi. We employ python-igraphs (*implementWithIgraphs()* method) library to generate a Pajek file for our community graph. This pajek file is imported to Gephi which allows us to utilize the fruchterman reingold layout algorithm along with setting node color, edge width among various other attributes. Refer to the Layouts Info directory to comprehend why Gephi is preferred over networkx and python-igraphs for our community detection plot.

5. Lastly, the node degree distribution graphs for message exchange social network are plotted using plotly again. Their CSV files are generated using *degreeNodeNumberCSV()* method which calculates the indegree and outdegree distributions for individual nodes. Furthermore, we manually calculate the best fit curve for the indegree and outdegree plots using the *LINEST* function in Excel. Please refer to *Degree_distribution_curve_fit.ods* in CSV files directory.