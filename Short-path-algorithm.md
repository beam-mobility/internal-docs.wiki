# TARGET
We need to be able to calculate the best and shortest path from one point to another using public transport. This will let users calculate their journeys using all the information we have regarding transport status.
For this we will be using our GTFS data and also the real time data acquisition from the vehicle devices.

## PHASES
For it we will have two phases to achieve the final solution:
1. Use static data from GTFS transport company data.
2. Add real time data obtained from the devices.

# PREVIOUS STUDY
The most used way to structure data for this kind of problem is to use a graph, which is a shape of nodes linked between them, with vectors with weights. 
The short path problem determine which is the shortest distance to go from one point to other. It assumes that the value associated the vectors (weights), represent distances. **It is applicable only to non-directed graphs**, which are graphs that between each pair of nodes can't be more than one link and it is always bidirectional.

One of the most used algorithms to solve this kind of problem is the [FLOYD-WARSHALL](https://en.wikipedia.org/wiki/Floyd%E2%80%93Warshall_algorithm), because it is simple and can be used with graphs with negative weights. But it complexity is too high, and doesn't depend on the density of the graph.

So we can use a different approach to get more optimal solution.

## [DIJKSTRA](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)
The Dijkstra's algorithm, taking one node s, determine the shortest path from this node to the rest of nodes of the graph. To calculate the shortest path between all of the nodes of the graph we need just to repeat the process for each of them:

<pre><code>
for each vertex s in Graph:
      for each vertex v in Graph:                 // Initializations
          dist[s][v]  := infinity;                // Unknown distance from s to v
      end for

      dist[s][s] := 0;                            // Distance from s to s
      Q := the set of all nodes in Graph;         // All nodes in the graph are
                                                  // unoptimized – thus are in Q

      while Q is not empty:                       // The main loop
          u := vertex in Q with smallest distance in dist[s][];
          remove u from Q;
          if dist[s][u] = infinity:
              break;                              // All remaining vertices are
          end if                                  // inaccessible from source
          
          for each neighbor v of u:               // Where v has not yet been 
                                                  // removed from Q.
              alt := dist[s][u] + dist_between(u, v);
              if alt < dist[s][v]:                // Relax (u,v,a)
                  dist[s][v]  := alt;
                  decrease-key v in Q;            // Reorder v in the Queue
              end if
          end for
      end while
end for

</code></pre>


Code adapted from wikipedia.

![dijistra problem gif](https://upload.wikimedia.org/wikipedia/commons/5/57/Dijkstra_Animation.gif)

![algorithm complexity](https://wikimedia.org/api/rest_v1/media/math/render/svg/e22162be85d06b346f3b7f7aad9746da0c1019c9)

(where |V| is the number of nodes and |E| is the number of edges)

This algorithm's complexity depends on the density of the links between nodes, so it is more optimal than FLOYD-WARSHALL in almost all the cases.

## [RAPTOR](https://www.microsoft.com/en-us/research/wp-content/uploads/2012/01/raptor_alenex.pdf)
WIP

# CASE STUDY
## Requirements
* No-directional graph representing all the data from the GTFS transport company data:
** Nodes are the bus stops
** Weights are the time it takes to go from one stop to the following
* Algorithm looking the fastest path:
** time waiting at bus stops is added to weights

## Possible optimisations
* Reduce the complexity deleting links slower that two contiguous
* Penalise bus change





# RESOURCES
[Wikipedia definition](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)
[Ideas for Optimisation](https://yusef.es/blog/2013/09/optimizacion-del-algoritmo-del-camino-mas-corto-entre-todos-los-nodos-de-un-grafo-no-dirigido/)

# REFERENCES
[opentriplanner](http://docs.opentripplanner.org/en/latest/)