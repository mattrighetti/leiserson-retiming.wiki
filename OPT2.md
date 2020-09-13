### Implementation
Given a synchronous circuit ![graph_prop], this algorithm determines a retiming **_r_** such that ![clock_symbol] is as small as possible.

1. Compute _W_ and _D_ using Algorithm WD.
2. Sort the element sin the range of _D_.
3. Binary search among the elements _D(u, v)_ for the minimum achievable clock period. To test whether each potential clock period _c_ is feasible, apply the Bellman-Ford algorithm to determine whether the conditions in theorem 7 can be satisfied.

### Time Complexity
![opt2_time_complex]

[opt2_time_complex]:https://render.githubusercontent.com/render/math?math=\theta(|V||E|log(|V|))
[clock_symbol]:https://render.githubusercontent.com/render/math?math=\Phi(G)
[graph_prop]:https://render.githubusercontent.com/render/math?math=G=<V,E,d,w>