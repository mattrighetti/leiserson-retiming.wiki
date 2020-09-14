### Implementation
Given a synchronous circuit ![graph_prop] and a desired clock period ![c], this algorithm produces a retiming ![r] of ![G] such that ![G_r] is a synchronous circuit with clock period ![clock_minor_c], if such a retiming exists.

1. For each vertex ![vinV], set ![deltaVZ].
2. Repeat the following ![V-1] times:
    1. Compute graph ![G_r] with the existing values for _r_.
    2. Run Algorithm CP on the graph ![G_r] to determine ![deltaV] for each vertex ![vinV].
    3. For eachv suchthat ![deltaVC], set ![deltaVR]
3. Run Algorithm CP on the circuit ![G_r]. If ![clock_up_c], then no feasible retiming exists. Otherwise, _r_ is the desired retiming.

[See in code](https://github.com/MattRighetti/leiserson-retiming/blob/6875912dda4f6fdf997e855bdd7bd59165c6deae/algorithms/binary_search/strategies.py#L11-L39)

### Time Complexity
![feas_time_complex]

[feas_time_complex]:https://render.githubusercontent.com/render/math?math=\theta(|V||E|)
[clock_minor_c]:https://render.githubusercontent.com/render/math?math=\Phi(G_r)\leqslant(c)
[clock_up_c]:https://render.githubusercontent.com/render/math?math=\Phi(G_r)\geq(c)
[G_r]:https://render.githubusercontent.com/render/math?math=G_r
[c]:https://render.githubusercontent.com/render/math?math=c
[r]:https://render.githubusercontent.com/render/math?math=r
[G]:https://render.githubusercontent.com/render/math?math=G
[graph_prop]:https://render.githubusercontent.com/render/math?math=G=<V,E,d,w>
[V-1]:https://render.githubusercontent.com/render/math?math=|V|-1
[vinV]:https://render.githubusercontent.com/render/math?math=v\in(V)
[deltaV]:https://render.githubusercontent.com/render/math?math=\triangle(v)
[deltaVZ]:https://render.githubusercontent.com/render/math?math=\triangle(v)=0
[deltaVC]:https://render.githubusercontent.com/render/math?math=\triangle(v)>c
[deltaVR]:https://render.githubusercontent.com/render/math?math=\triangle(v)=r(v)+plus+1