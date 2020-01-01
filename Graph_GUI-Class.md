# Graph_GUI Class

Package: **gui**.   
Graph_GUI class extends **JFrame** class and implements **MouseListener** interface. 
This class represents a graph as a User Interface, and allows run algorithms on it.
The operations can be made on graph:
* _File_: Save, Load.
* _Graph_: Add Edge, Remove Edge, Remove Node.
* _Algorithms_: Shortest Path, isConnected, TSP.

Object variables:
* _**private graph g**_: contains the graph need to be drawn.
* _**private Graph_Algo algo**_: algorithms on the graph
* _**private int curr_mc**_: contains the changes modified.

### Constructors and methods implemented:

* _**public Graph_GUI()**_: default constructor, draw an empty graph.
* _**public Graph_GUI(graph g)**_: initialize graph and draw it.
* _**private void initGUI()**_: initialize the GUI window.
* _**public void addEdgeGUI()**_: initialize the addEdge window.
* _**public void removeEdgeGUI()**_: initialize the removeEdge window.
* _**public void removeNodeGUI()**_: initialize the removeNode window.
* _**private void isConnectedGUI()**_: initialize the isConnected window.
* _**private void shortestPathGUI()**_: initialize the shortestPath window.
* _**private void tspGUI()**_: initialize the TSP window.
* _**public void writeFileDialog()**_: initialize the save file dialog.
* _**public void readFileDialog()**_: initialize the load file dialog.
* _**public void paint(Graphics g)**_: painting the graph.
* _**public void setRandLocations(int height, int width)**_: set random location to the graph nodes in given limits.
* _**public void mousePressed(MouseEvent e)**_: add nodes when clicking on the screen.

**Example:**
```java
DGraph g = new DGraph(5);
Graph_GUI gui = new Graph_GUI(g); //Draw the graph
```