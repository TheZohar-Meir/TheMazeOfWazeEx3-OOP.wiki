# MyGameGUI
#### * This class represents the game itself and all the Graphics around.
#### * The class extends JFrame and implements ActionListener , Serializable ,GraphRefresher and MouseListener. 
#### * At this class you have to choose if you want to play the game manually or automatically
#### * The game purpose is to pick up as many fruits as you can.
#### * At a manual game mode you prees once to select a robot and twice in order to send him to a new vertex.
#### * © authors: Zohar and Lidor.

Each GUI has some self fields:
### Class fields : ###
 * Double EPSILON - simply a tiny number to calculate distances.
 *  ArrayList<Fruit> FruitsList - an array list of Fruits to hold the fruits in the game.
 *  ArrayList<Robot> RobotsList - an array list of Robots to hold the robots in the game.
 * 	DG - a graph of type DGraph to hold and present data.
 *  GA - a graph of type Graph_Algo to calculate algorithms.
 *  GG - a general graph of type graph.
 *  Final doubles : min_x,min_y,max_x,max_y - to hold the sizes of the window as coordinates and use them with scale function.
 *	Final int fram - a final int that represents the window size.
 *  game_services game - the current running game.
 *	boolean Auto - true if the game is auto false if the game is manual.
 *  boolean PaintRobots - true if the robots in a paint process false if not.
 *  boolean PaintFruits - true if the robots in a paint process false if not.
 *  boolean @@@@KMLExporting@@@@@ - true if we are exporting the KML atm false if not.
 *  Thread ourT - a thread to run and refresh the GUI all the time.
 *  Static int numOfSenerio - an int to hold the current game scenario.
 *  static String @@@@@@KML_file_name@@@@@ -  the KML saved file name.
 *  KML k - an object of type KML * See class for more info.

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

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

**int getMC()-** returns the MC number of the graph.

