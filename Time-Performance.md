### WD
![wd_node_performance](https://i.imgur.com/rtQxnFy.png)

The [WD algorithm](https://github.com/MattRighetti/leiserson-retiming/wiki/WD) is the most time consuming. The greater the number of nodes in the graph, the more time the algorithm will take to generate both _W_ and _D_. I can also point out that, indeed, the function that takes most of the time is the **_Floyd-Warshall_** algorithm for the all-pairs shortes path finding.
### OPT1 vs OPT2
![node_performance](https://i.imgur.com/uKuwE0h.png)

These results show that OPT1 performs better, that is because the Bellman-Ford algorithm runs on a C++ library linked to Python while OPT2 has been completely implemented using Python code