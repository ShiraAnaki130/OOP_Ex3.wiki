# data structure
this project represents a data structure of a directed weighted graph in python.

This structure has the following classes:

![](https://i.ibb.co/qB1WBw7/gray.jpg)
NodeData: This class represents the vertexes on the graph. each vertex keeps a dict with the keys and weight of the node connected with the direction from the node and a dict with the keys and weight of the node connected with the direction to the node.

![](https://i.ibb.co/qB1WBw7/gray.jpg)
DiGraph: This class represents a directed weighted graph and has methods: add nodes and edges, remove nodes and edges, and function that returns dict of all vertexes on the graph, dict of all the edges connected from a given key, and a dict of all the edges connected to a given key.

![](https://i.ibb.co/qB1WBw7/gray.jpg)
GraphAlgo: This class of the algorithms for this data structure includes: save, load, plot, shortest path, and connected component for a given key and for all the graph.

# graphs plot

![](https://i.ibb.co/fp46dDf/mingraph.png)

![](https://i.ibb.co/QrwRQ3Z/oop3.jpg)

# algorithms comparison 
we compare our solution for this data structure algorithms on three algorithms: shortest path, connected component for a key, and for all graph.
 
###  Legend 
![](https://i.ibb.co/yBw8zfw/greenpng.jpg)
our solution in python.

![](https://i.ibb.co/qjSDvk1/blue.jpg)
our previous assignment in java with additional methods we added for the comparison.

![](https://i.ibb.co/4SGhPGP/orang.jpg)
networkx class in python that represents graphs we compared with the DiGraph structure.

### computer specs 

![](https://i.ibb.co/qB1WBw7/gray.jpg)
CPU: i5-8265U

![](https://i.ibb.co/qB1WBw7/gray.jpg)
CORES: 4

![](https://i.ibb.co/qB1WBw7/gray.jpg)
RAM: 8 G

## shortest path
The three structures implement this question with the Dijkstra algorithm, in our solution we return a tuple with the path and the distance.
the two rather structures need to perform two different functions to the same result.
for the comparison, we run the algorithm from the first node 0 to the biggest key node on the graph. 

**The results of the comparison** (_time in seconds / tested graph_):

![](https://i.ibb.co/m8Stv67/shortest-path.png) 

## connected component
we implement this function with the BFS algorithm on the graph and transpose graph.
for the comparison, we translated this function into java and compared the run time with key 0. 

**The results of the comparison** (_time in seconds / tested graph_):

![](https://i.ibb.co/YNtYZxw/connected-component-0.png)

## connected components
This function in our implementation calls the connected component function with the vertexes keys the algorithm still didn't check.

**The results of the comparison** (_time in seconds / tested graph_):

![](https://i.ibb.co/vXT695C/strong-connected-components.png)

## conclusion 
In conclusion, the networkx class is faster than our solution in python and java. we can see that our solution in python runs better with smaller graphs and the solution in java is more stable than python in bigger graphs. 



  
