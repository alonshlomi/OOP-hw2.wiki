# Node Class

Package: **dataStructure**.  
Node class implements **node_data** and **Serializable** interface.

Object variables:
* _**int key**_ which represents the Node's key.
* _**Point3d location**_ which determine the Node's location on the graph GUI.
* _**int tag**_ for algorithms use.
* _**double weight**_ for algorithms use.
* _**String info**_ for algorithms use.

### Constructors and methods implemented:

* _**public Node()**_: default constructor.
* _**public Node(int key)**_: initialize key.
* _**public Node(node_data other)**_: copy constructor.
* _**public boolean equals(Object o)**_: return true if and only if the keys are equal.
* _**public String toString()**_.

### Static functions, Getters and Setters:

* _**public static final Node_Comparator _Comp**_: Compare nodes by weight.
* _**public int getKey()**_: returns the key.
* _**public Point3D getLocation()**_: returns the location.
* _**public void setLocation(Point3D p)**_: set the location.
* _**public double getWeight()**_: returns the weight.
* _**public void setWeight(double w)**_: set the weight.
* _**public String getInfo()**_: returns the info.
* _**public void setInfo(String s)**_: set the info.
* _**public int getTag()**_: returns the tag.
* _**public void setTag(int t)**_: set the tag.

**Example:**
```java
Node n = new Node(5);
Node copy = new Node(n);
```