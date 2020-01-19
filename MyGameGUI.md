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

The class has two kind of constructors:

**1. Default one -public MyGameGUI() -** sets all values to zeros and null.

**2. Specific one - MyGameGUI(DGraph Dgraph)-** A constructor that builds the GUI with a given graph as input.


#### Other functions:

**private void initGUI(DGraph DGraph)-** This method is the first method we run in order to set the data we need in order to display the GUI We also set the size of the window and creates the menu bar on this function. We create here a Thread in order to refresh the display of the GUI as long as the game runs.

**public void paint(Graphics g)-** This method sets the graphics of the GUI. After that we call to three other functions to paint the objects as well. On this method we also set the background of the GUI.

**public Graphics paintRobot(Graphics g)-**This method gets as input this GUI Graphics , After that we check if our list of robots is empty. 

**public Graphics paintFruit(Graphics g)-** Very slimier to the paint robots function, the different is that here we paint the Fruits.  We simply run on the fruitsList and paint each fruit on its right position and adding an image according to the fruit type.

**public void paintGraph(Graphics g)-** This method initialize the GUI's graphics to display the graph given from the server.We run on the vertexes and edges and simply draw them with filloval.

**private edge_data findFruitEdge(Fruit f)-** This method created in order to find the edge that the fruit is placed on.this method based on distance:First we calculate the distance between a node to the fruit. Then we calculate the distance between this node's dest to the fruit.We summary the distances and if both of them together equal to the distance between the node to his dest then we know that the fruit is on this specific edge.

**private void clear()-** This method created in order to clean all of the data that was inserted before you start a new game.

**private double dist(Point3D p, Point3D p2)-** This method gets 2 points and returns the distance between of them.

**public void graphUpdate()** 	 *  Our class must inherited functions because we implements other classes. This method simply update the graph by sending it to refresh.

**private void CreateAuto()-**This method Called when you prees the CreateAuto on the GUi's menu bar. When it called she asks for a scenario number , sends the input to the Server and gets the values of the graph robots and fruits. After setting this data we call to three other methods to initialize the GUI robots and fruits.

**public void MoveAutoGame (game_service game)** This method is responsible to move the Robots automatically on the game. Here we have to transform our DGraph to an Algo_Graph in order to use Graph_Algo shortestPath algorithm we simply check for each robot which fruit is the closest to him and sent him to that fruit location with the game.move and chooseNextEdge commands of the server.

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

