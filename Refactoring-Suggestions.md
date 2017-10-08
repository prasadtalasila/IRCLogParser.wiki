1. Use better data structures (may be radix tree) for nicknames, keywords, chat logs.
1. Functional programming concepts of Python can be used to simplify the lot of inner functions. See [overview](https://docs.python.org/2/howto/functional.html), tutorials -  [1](https://www.protechtraining.com/bookshelf/python_fundamentals_tutorial/functional_programming?ncr=1), [2](https://realpython.com/blog/python/inner-functions-what-are-they-good-for/)
1. Use concurrency to reduce the analysis time. We can use python multiprocessing module for introducing concurrency into the project.


### Performance Bottlenecks ###
The [code base](https://github.com/kaushik-rohit/IRCLogParser/tree/slack) has been run on slackware for the month of Jan 2013. Here are a few run time and memory consumption numbers.

**Conversation Characteristics**    

| Date Range | Run Time  | Virtual Memory | Resident Memory |
|:--------:|:----------:|:----------:|:----------:|
| 3 days (1 to 3 Jan, 2013) | 9 sec | 640MB | 150MB |
| 13 days (1 to 13 Jan, 2013) | 133 sec | 730MB | 240MB |
| 31 days (1 to 31 Jan, 2013) | 600 sec | 640MB | 180MB |


__Lesson__: solve [issue-175](https://github.com/prasadtalasila/IRCLogParser/issues/175) and simplify both `channel.conv_len_conv_refr_time()` and `channel.response_time()` functions.


**Major Problem Areas**    
In the following table graph is a short notation for message exchange graph.    

| Date Range | graph stats | generate graph  | save graph using dot | conversation characteristics |
|:--------:|:----------:|:----------:|:----------:|:----------:|
| 3 days (1 to 3 Jan, 2013) | 66 users, 494 messages | 10 sec |  0.8 sec |  9 sec |
| 13 days (1 to 13 Jan, 2013) | 195 users, 2833 messages | 114 sec |  243 sec |  133 sec |
| 31 days (1 to 31 Jan, 2013) | 337 users, 6999 messages | 215 sec | > 1 hr | 600 sec |

generate graph is done using `network.message_number_graph()` function.    
save graph using dot command is done using `saver.draw_nx_graph()` function.    
Both these functions involve drawing large graphs; that's why they are slower.

The performance of vis.plot_infomap_igraph() function.

| Date Range | graph size | execution time  |
|:----------:|:----------:|:----------:|
| 3 days (1 to 3 Jan, 2013) |  users,  messages |  sec |
| 13 days (1 to 3 Jan, 2013) |  users,  messages |  sec |
| 31 days (1 to 31 Jan, 2013) |  users,  messages | does not end even after 3 hrs |

