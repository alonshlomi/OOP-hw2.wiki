# Graph_Algo Class

Package: **algorithms**.  
Graph_Algo class implements **graph_algorithms** interface.
This class represents the "regular" Graph Theory algorithms including:

* Clone graph.
* Init graph.
* Save graph.
* Connectivity of the graph.
* Shortest path between 2 nodes.

Object Variable:
* _**graph g**_: the graph that computes the algorithms.

### Constructors and methods implemented:

* _**public Graph_Algo()**_: default constructor.
* _**public Graph_Algo(graph g)**_: initialize the graph.
* _**public void init(graph g)**_: initialize method.
* _**public void init(String file_name)**_: initialize graph from file, using deserialize.
* _**public void save(String file_name)**_: save graph to file, using serialize.
* _**public boolean isConnected()**_: check whether the graph is connected or not.
* _**public double shortestPathDist(int src, int dest)**_: computes the shortest path distance between 2 given nodes, using Dijksta's algorithm.
* _**public List<node_data> shortestPath(int src, int dest)**_: returns a list of nodes in the shortest path.
* _**public List<node_data> TSP(List<Integer> targets)**_: returns list of nodes that represent the path going over the targets nodes.
* _**public graph copy()**_: returns a deep copy of the graph.

**Example**:
```java
DGraph g = new DGraph(5);
Graph_Algo ga = new Graph_Algo();
ga.init(g);
double ans = ga.shortestPathDist(0,5); //In this case returns INFINITY
List<node_data> ans_list = ga.shortestPath(0,5); //In this case returns null
graph copy = ga.copy();
```