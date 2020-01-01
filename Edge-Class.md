# Edge Class

Package: **dataStructure**.  
Edge class implements **edge_data** and **Serializable** interface.

Object variables:
* _**node_data src**_: which point on the source node.
* _**node_data dest**_: which point on the destination node.
* _**double weight**_: holds the weight of this edge.
* _**int tag**_: for algorithms use.
* _**String info**_: for algorithms use.

### Constructors, Getters and Setters implemented: 

* _**public Edge()**_: default constructor. 
* _**public Edge(node_data src, node_data dest, double weight)**_: initialize the edge.
* _**public int getSrc()**_: returns the key of the source node.
* _**public int getDest()**_: returns the key of the destination node.
* _**public double getWeight()**_: returns the weight of the edge.
* _**public String getInfo()**_: returns the info of the edge.
* _**public void setInfo(String s)**_: sets the info.
* _**public int getTag()**_: returns the tag of the edge.
* _**public void setTag(int t)**_: sets the tag.

##### Example:

```java
Node n1 = new Node(0);
Node n2 = new Node(1);
Edge e = new Edge(n1,n2,22.5);
```