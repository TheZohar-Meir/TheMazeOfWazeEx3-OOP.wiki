# Graph_Algo
#### * This class represents the set of graph-theory algorithms
#### * The class implements graph_algorithm interface and java's Serializable interface. 
#### * © authors: Zohar and Lidor.

Each Graph has some self fields:
* Each Graph_Algo has a field of graph named ga(graph algorithm).
* final long serialVersionUID = 1L - must be written as part of extending Serializable interface.

#### functions:

**void init(graph g)-**  This function initializes ga from a given graph.

**void init(String file_name)-** This function initializes ga from a given text file.

**void save(String file_name)-** saves the current graph into a text file.

**boolean isConnected()-** this method checks if the current graph is strongly connected or not.

**double shortestPathDist(int src, int dest)-** this function returns the summary of the weight of all edges between the shortest path between source node to destination node.

**List<node_data> shortestPath(int src, int dest)-** return a list of the nodes you need to travel in order to pass the thrill between the given source node to the destination node withing the shortest path.

**List<node_data> TSP(List<Integer> targets)-** this function returns a List of nodes you have to travel at the most efficient way in order to travel all the nodes on the input List.

**graph copy()-** This function return a deep copy graph of this.ga

**void ClearTags() -** This function changes all of the current graph Nodes Tags to 0.

**void resetNodes() -** This function changes all Nodes Tag to 0 and weight to infinity.

**void dijkstra(int src)-** this method execute dijkstra algorithm on our data structures .
