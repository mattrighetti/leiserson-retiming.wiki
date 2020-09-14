### WD
![wd_node_performance](https://i.imgur.com/rtQxnFy.png)

The [WD algorithm](https://github.com/MattRighetti/leiserson-retiming/wiki/WD) is the most time consuming. The greater the number of nodes in the graph, the more time the algorithm will take to generate both _W_ and _D_. This is due to the facts that the function for all-pairs shortest path finding by **_Floyd-Warshall_** takes the majority of time and has a big time complexity dependent on the number of nodes in the graph.

### OPT1 vs OPT2
![node_performance](https://i.imgur.com/uKuwE0h.png)

In this case [OPT1](https://github.com/MattRighetti/leiserson-retiming/wiki/OPT1) performs better than [OPT2](https://github.com/MattRighetti/leiserson-retiming/wiki/OPT2), that is because the _Bellman-Ford_ algorithm that can be found in the NetworkX library is linked to a C++ library that makes it a lot faster than the Python implementation of OPT2 which introduces a noticeable overhead that reflects on worse time performance.