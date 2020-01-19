# DGraph
#### * This class represents the Graph itself.
#### * The class implements graph interface and java's Serializable interface. 
#### * © authors: Zohar and Lidor.

Each Graph has some self fields:
* Each DGraph has a HashMap field of Nodes wich there the key set as the Node Key and the values are the node_data, each DGraph also has another HashMap field which there each key is a node_data and its values are HashMaps of edge_data.
* int nodeSize- represents the number of Nodes inside this Dgraph. 
* int edgeSize- represents the number of Edges inside this Dgraph. 
* int MC- represents the version of the graph (each time you change a value in the graph MC is increased by 1).

The class has one kind of constructor:

**1. Default one -public DGraph() -** sets all values to zeros and null.

#### Other functions:

**node_data getNode(int key)-** return the node with the input key with the use of the HashMap withing O(1) running time complexity.

**edge_data getEdge(int src, int dest)-** return an Edge that has the inputs source and destination values inside the graph.

**void addNode(node_data n)-** adds the Node n to the Graph , we first checks if its not exist in the graph already and if so we add it to the graph while we updating MC and NodeSize fields.

**void connect(int src, int dest, double w)-** this method checks if the given source node is exist in  the graph and if so it creates a temp node that will represent dest inut and creating an edge between the two of them.

**Collection<node_data> getV()-** return a collection of Nodes that contains all nodes inside the graph we do so simply with the .values java's command on the hashmap.

**Collection<edge_data> getE(int node_id)-** return a collection of the input node Edge's.

**node_data removeNode(int key)-** removing the given Node fro the graph, also disconnect all his edges and the edges that he is them's destination , also update NodeSize.

**edge_data removeEdge(int src, int dest)-** removing the edge between the two given nodes.

**int nodeSize()-** returns the number of Nodes in the graph.

**int edgeSize()-** returns the number of edges in the graph.

**int getMC()-** returns the MC number of the graph.

