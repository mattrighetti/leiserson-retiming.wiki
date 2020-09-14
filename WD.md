### Implementation
Given a synchronous circuit ![graph_prop],this algorithm computes ![wuv] and ![duv] for all ![uvinV] such that _u_ is connected to _v_ in _G_.

1. Weight each edge ![pair_arrow] in _E_ with the ordered pair ![pair]
2. Using the weighting from step 1, compute the weight of the shortest path joining each connected pair of vertices by solving an all-pairs shortest-paths algorithm (Floyd-Warshall performs best in dense graphs)
3. For each shortest-path weight ![pair2] between two vertices u and v, set ![formula1] and ![formula2]

[See in code](https://github.com/MattRighetti/leiserson-retiming/blob/6875912dda4f6fdf997e855bdd7bd59165c6deae/algorithms/wd.py#L8-L37)

### Time complexity
![time_complexity](https://render.githubusercontent.com/render/math?math=\theta(n^3))

[graph_prop]:https://render.githubusercontent.com/render/math?math=G=<V,E,d,w>
[wuv]:https://render.githubusercontent.com/render/math?math=W(u,v)
[duv]:https://render.githubusercontent.com/render/math?math=D(u,v)
[uvinV]:https://render.githubusercontent.com/render/math?math=u,v\in(V)
[pair_arrow]:https://render.githubusercontent.com/render/math?math=u\longrightarrow(?)
[pair]:https://render.githubusercontent.com/render/math?math=(w(e),-d(u))
[pair2]:https://render.githubusercontent.com/render/math?math=(x,y)
[formula1]:https://render.githubusercontent.com/render/math?math=W(u,v)\leftarrow(x)
[formula2]:https://render.githubusercontent.com/render/math?math=D(u,v)\leftarrow(d(v)-y)