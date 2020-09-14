### Implementation
Given a synchronous circuit ![graph_prop], this algorithm determines a retiming **_r_** such that ![clock_symbol] is as small as possible.

1. Compute _W_ and _D_ using Algorithm WD.
2. Sort the element sin the range of _D_.
3. Binary search among the elements _D(u, v)_ for the minimum achievable clock period. To test whether each potential clock period _c_ is feasible, apply the Bellman-Ford algorithm to determine whether the conditions in theorem 7 can be satisfied.

[See in code](https://github.com/MattRighetti/leiserson-retiming/blob/6875912dda4f6fdf997e855bdd7bd59165c6deae/algorithms/retiming/strategies.py#L10-L34)

### Time Complexity
![opt1_time_complex]

[opt1_time_complex]:https://render.githubusercontent.com/render/math?math=\theta(|V|^3log(|V|))
[clock_symbol]:https://render.githubusercontent.com/render/math?math=\Phi(G)
[graph_prop]:https://render.githubusercontent.com/render/math?math=G=<V,E,d,w>