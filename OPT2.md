### Implementation
Given a synchronous circuit ![graph_prop], this algorithm determines a retiming **_r_** such that ![clock_symbol] is as small as possible.

Run algorithm [OPT1](https://github.com/MattRighetti/leiserson-retiming/wiki/OPT1) using algorithm [FEAS](https://github.com/MattRighetti/leiserson-retiming/wiki/FEAS) in step 3, rather than Bellman-Ford algorithm, to test whether each potential clock period _c_ is feasible.

[See in code](https://github.com/MattRighetti/leiserson-retiming/blob/6875912dda4f6fdf997e855bdd7bd59165c6deae/algorithms/retiming/strategies.py#L37-L64)

### Time Complexity
![opt2_time_complex]

[opt2_time_complex]:https://render.githubusercontent.com/render/math?math=\theta(|V||E|log(|V|))
[clock_symbol]:https://render.githubusercontent.com/render/math?math=\Phi(G)
[graph_prop]:https://render.githubusercontent.com/render/math?math=G=<V,E,d,w>