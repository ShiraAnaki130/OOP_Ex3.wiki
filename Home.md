# data structure
this project represents a data structure of a directed weighted graph in python.

This structure has the following classes:

![](https://cdn1.bbcode0.com/uploads/2021/1/11/701fd541c7516e3bb7c47d72c2b3bd6b-full.jpg)
NodeData: This class represents the vertexes on the graph. each vertex keeps a dict with the keys and weight of the node connected with the direction from the node and a dict with the keys and weight of the node connected with the direction to the node.

![](https://cdn1.bbcode0.com/uploads/2021/1/11/701fd541c7516e3bb7c47d72c2b3bd6b-full.jpg)
DiGraph: This class represents a directed weighted graph and has methods: add nodes and edges, remove nodes and edges, and function that returns dict of all vertexes on the graph, dict of all the edges connected from a given key, and a dict of all the edges connected to a given key.

![](https://cdn1.bbcode0.com/uploads/2021/1/11/701fd541c7516e3bb7c47d72c2b3bd6b-full.jpg)
GraphAlgo: This class of the algorithms for this data structure includes: save, load, plot, shortest path, and connected component for a given key and for all the graph.

# graphs plot

![](https://cdn1.bbcode0.com/uploads/2021/1/11/7a0f261af94333aa20f8f79f1e2706a1-full.png)

![](https://cdn1.bbcode0.com/uploads/2021/1/11/49abda98e391804988e00b16aad26494-full.jpg)

# algorithms comparison 
we compare our solution for this data structure algorithms on three algorithms: shortest path, connected component for a key, and for all graph.
 
###  Legend 
![](https://cdn1.bbcode0.com/uploads/2021/1/11/9e64206af7f3715a6a03a5f342a70c5b-full.jpg)
our solution in python.

![](https://cdn1.bbcode0.com/uploads/2021/1/11/bcee4eedf920069b9b5c5587cf20bee6-full.jpg)
our previous assignment in java with additional methods we added for the comparison.

![](https://cdn1.bbcode0.com/uploads/2021/1/11/bc55b777e052823be3b409f6d7fa15df-full.jpg)
networkx class in python that represents graphs we compared with the DiGraph structure.

### computer specs 

![](https://cdn1.bbcode0.com/uploads/2021/1/11/701fd541c7516e3bb7c47d72c2b3bd6b-full.jpg)
CPU: i5-8265U

![](https://cdn1.bbcode0.com/uploads/2021/1/11/701fd541c7516e3bb7c47d72c2b3bd6b-full.jpg)
CORES: 4

![](https://cdn1.bbcode0.com/uploads/2021/1/11/701fd541c7516e3bb7c47d72c2b3bd6b-full.jpg)
RAM: 8 G

## shortest path
The three structures implement this question with the Dijkstra algorithm, in our solution we return a tuple with the path and the distance.
the two rather structures need to perform two different functions to the same result.
for the comparison, we run the algorithm from the first node 0 to the biggest key node on the graph. 

**The results of the comparison** (_time in seconds / tested graph_):

![](https://cdn1.bbcode0.com/uploads/2021/1/11/4c1c9764e9f938b6459a2ccfcbce28df-full.png) 

## connected component
we implement this function with the BFS algorithm on the graph and transpose graph.
for the comparison, we translated this function into java and compared the run time with key 0. 

**The results of the comparison** (_time in seconds / tested graph_):

![](https://cdn1.bbcode0.com/uploads/2021/1/11/027aeada7f41a4335d7b4a5e630a1263-full.png)

## connected components
This function in our implementation calls the connected component function with the vertexes keys the algorithm still didn't check.

**The results of the comparison** (_time in seconds / tested graph_):

![](https://cdn1.bbcode0.com/uploads/2021/1/11/bc414060113038c94f8f40d3f4dcda65-full.png)

## conclusion 
In conclusion, the networkx class is faster than our solution in python and java. we can see that our solution in python runs better with smaller graphs and the solution in java is more stable than python in bigger graphs. 



  
