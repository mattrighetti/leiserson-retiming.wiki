### WD
![wd_node_performance](https://i.imgur.com/rtQxnFy.png)

The [WD algorithm](https://github.com/MattRighetti/leiserson-retiming/wiki/WD) is the most time consuming. The greater the number of nodes in the graph, the more time the algorithm will take to generate both _W_ and _D_. This is due to the facts that the function for all-pairs shortest path finding by **_Floyd-Warshall_** takes the majority of time and has a big time complexity dependent on the number of nodes in the graph.

### OPT1 vs OPT2
![node_performance](https://i.imgur.com/uKuwE0h.png)

These results show that OPT1 performs better, that is because the Bellman-Ford algorithm runs on a C++ library linked to Python while OPT2 has been completely implemented using Python code