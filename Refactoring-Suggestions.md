1. Use better data structures (may be radix tree) for nicknames, keywords, chat logs.
1. Functional programming concepts of Python can be used to simplify the lot of inner functions. See [overview](https://docs.python.org/2/howto/functional.html), tutorials -  [1](https://www.protechtraining.com/bookshelf/python_fundamentals_tutorial/functional_programming?ncr=1), [2](https://realpython.com/blog/python/inner-functions-what-are-they-good-for/)
1. Use concurrency to reduce the analysis time. We can use python multiprocessing module for introducing concurrency into the project. 
1. Use pajek software for hierarchical community detection and visualization of large scale networks.    


## Performance Bottlenecks ##
The [code base](https://github.com/prasadtalasila/IRCLogParser/tree/dev) has been run on slackware for the month of Jan 2013. Here are a few run time and memory consumption numbers.

### Conversation Characteristics ###    

| Date Range | Run Time  | Virtual Memory | Resident Memory |
|:--------:|:----------:|:----------:|:----------:|
| 3 days (1 to 3 Jan, 2013) | 9 sec | 640MB | 150MB |
| 13 days (1 to 13 Jan, 2013) | 133 sec | 730MB | 240MB |
| 31 days (1 to 31 Jan, 2013) | 600 sec | 640MB | 180MB |
| 186 days (1-Jan to 30-Jun, 2013) | does not finish in 4 hrs | 640MB | 180MB |


__Lesson__: solve [issue-175](https://github.com/prasadtalasila/IRCLogParser/issues/175) and simplify both `channel.conv_len_conv_refr_time()` and `channel.response_time()` functions.


### Message Exchange Graph ###    
In the following table graph is a short notation for message exchange graph.    

| Date Range | graph stats | generate graph  | save graph using dot | conversation characteristics |
|:--------:|:----------:|:----------:|:----------:|:----------:|
| 3 days (1 to 3 Jan, 2013) | 66 users, 494 messages | 10 sec |  0.8 sec |  9 sec |
| 13 days (1 to 13 Jan, 2013) | 195 users, 2833 messages | 114 sec |  243 sec |  133 sec |
| 31 days (1 to 31 Jan, 2013) | 337 users, 6999 messages | 215 sec | > 1 hr | 600 sec |
| 186 days (1-Jan to 30-Jun, 2013) | 768 users, 26812 messages | 870 sec | not tried | does not finish in 4 hrs |

generate graph is done using `network.message_number_graph()` function.    
save graph using dot command is done using `saver.draw_nx_graph()` function.    
Both these functions involve drawing large graphs; that's why they are slower.

### Plot of Infomaps Communities ###
The performance of vis.plot_infomap_igraph() function.
(memory consumption remains stable at 640MB of virtual memory for all cases)    

| Date Range | edge weight cutoff | graph size | execution time  |
|:----------:|:----------:|:----------:|:----------:|
| 5 days (1 to 5 Jan, 2013) | 0 | 95 users, 960 messages | 0.4 sec |
| 5 days (1 to 5 Jan, 2013) | 10 | 18 users, 245 messages | 0.1 sec |
| 5 days (1 to 5 Jan, 2013) | 20 | 2 users, 20 messages | 0.05 sec |
| 13 days (1 to 13 Jan, 2013) | 0 | 195 users, 2833 messages | 1 sec |
| 13 days (1 to 13 Jan, 2013) | 10 | 30 users, 1059 messages | 0.12 sec |
| 13 days (1 to 13 Jan, 2013) | 20 | 9 users, 464 messages | 0.07 sec |
| 31 days (1 to 31 Jan, 2013) | 0 |  337 users, 6999 messages | does not finish in 50 minutes |
| 31 days (1 to 31 Jan, 2013) | 10 | 61 users, 3145 messages | 0.24 sec |
| 31 days (1 to 31 Jan, 2013) | 20 | 27 users, 1915 messages | 0.11 sec |

This function uses igraph.plot() which is the likely culprit for the delay.


### HITS Algorithm ###

The performance of network.identify_hubs_and_experts() function.    
(memory consumption remains stable at 840MB of virtual memory for all cases)    
This function internally makes calls to network.message_number_graph() and networkx.hits() functions.    

| Date Range | edge weight cutoff | graph size | execution time  | generate graph |
|:----------:|:----------:|:----------:|:----------:|:----------:|
| 31 days (1 to 31 Jan, 2013) | 10 |  | 480 sec | 213 sec |
| 186 days (1-Jan to 30-Jun, 2013) | 10 |  | 2428 sec | 870 sec |

Even after accounting for the time taken to generate the graph, HITS is an exponential algorithm.    


