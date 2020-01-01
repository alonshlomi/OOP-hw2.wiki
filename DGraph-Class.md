# DGraph Class

Package: **dataStructure**.  
DGraph class implements **graph** and **Serializable** interfaces. 

Object variables:
* _**LinkedHashMap<Integer, node_data> nodes**_: data structure that contains Nodes, the key holds the node's key and the value is the object.
* _**LinkedHashMap<Integer, LinkedHashMap<Integer, edge_data>> edges**_: data structure that contains the Edges, the key holds the source node's key and the value is a hashmap of edges inserted by destination node's key.
* _**int num_of_nodes**_: counter of nodes.
* _**int num_of_edges**_: counter of edges.
* _**int mode_count**_: counter of num of changes.

### Constructors and methods implemented: 
* _**public DGraph()**_: Initialize an empty graph.
* _**public DGraph(int key)**_: Initialize a graph with given num of nodes.
* _**public node_data getNode(int key)**_: returns node by given key.
* _**public edge_data getEdge(int src, int dest)**_: returns edge by given source and destination.
* _**public void addNode(node_data n)**_: add node to the graph.
* _**public void connect(int src, int dest, double w)**_: connect edge between 2 nodes with given keys and weight.
* _**public Collection<node_data> getV()**_: returns a collection of the graph nodes.
* _**public Collection<edge_data> getE(int node_id)**_: returns a collection of specific node's edges.
* _**public node_data removeNode(int key)**_: remove the node from the graph, and all edges related to this node, returns the node that removed.
* _**public edge_data removeEdge(int src, int dest)**_: remove edge by given keys.
* _**public int nodeSize()**_: returns the num of nodes.
* _**public int edgeSize()**_: returns the num of edges.
* _**public int getMC()**_: returns the mode count.

**Example**:
```java
DGraph g = new DGraph(5);
g.connect(0,1,20);
g.connect(0,2,30);
g.connect(1,2,40);
node_data n = g.getNode(5);
edge_data e = g.getEdge(0,1);
g.removeNode(0);
```
