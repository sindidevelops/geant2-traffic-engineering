# Traffic Engineering on GEANT2 using Graph Theory and Linear Programming

Routing optimisation on a model of GEANT2, the pan-European research network (32 nodes, 55 links). The project compares cheapest-path routing with load-balanced routing for single and multiple traffic demands.

Completed for Network Systems 3 (NSS370S) at the Cape Peninsula University of Technology.

## Objectives

- Model the network as a weighted, capacitated graph
- Find shortest paths with Dijkstra's algorithm
- Solve **min-cost flow** (lowest total routing cost)
- Solve **min-max utilisation** (lowest load on the busiest link)
- Compare single-commodity (SCF) and multi-commodity (MCF) flow

## Tools

Python, NetworkX, PuLP (CBC solver), pandas, Matplotlib

## Model

For flow `x[k,i,j]` of commodity `k` on link `(i,j)`, with link weight `w` and capacity `c`:

| Model | Objective | Capacity constraint |
|---|---|---|
| Min-cost | minimise Σ w[i,j] · x[k,i,j] | total flow on link ≤ c[i,j] |
| Min-max | minimise U | total flow on link ≤ U · c[i,j] |

Both models enforce flow conservation at every node and non-negative flows.

## Traffic demands

**SCF:** node 30 → node 22, 330 Mbps

**MCF:** five demands, 1,320 Mbps in total

| Commodity | Source | Destination | Demand (Mbps) |
|---|---|---|---|
| 1 | 30 | 22 | 132 |
| 2 | 32 | 26 | 198 |
| 3 | 2 | 30 | 264 |
| 4 | 4 | 2 | 330 |
| 5 | 6 | 7 | 396 |

## Results

| Model | Total cost | Maximum link utilisation |
|---|---|---|
| SCF min-cost | 5,610 | 13.2% |
| SCF min-max | not reported | 1.1% |
| MCF min-cost | 16,236 | 7.92% |
| MCF min-max | not reported | 1.98% |

- The shortest path from node 30 to node 22 is **30 → 24 → 23 → 22** (path cost 17).
- For the same five demands, min-max routing reduced peak utilisation from 7.92% to 1.98%.
- All demands were met without scaling them down.

<!-- Add a plot: save it as images/shortest_path.png, then remove these comment markers
![Shortest path on GEANT2](images/shortest_path.png)
-->

## How to run

```bash
pip install -r requirements.txt
python3 flow_generator.py   # creates the demand CSV files
python3 your_solver.py      # replace with your solver script name
```

## Future work

- Time-varying traffic
- Link failure and resilience analysis
- Traffic prediction with machine learning
- Integration with software-defined networking

## Author

Masindi Tshedza Nemasisi

## Credits

The flow generator was written by Dr A. Brandt (CPUT).
