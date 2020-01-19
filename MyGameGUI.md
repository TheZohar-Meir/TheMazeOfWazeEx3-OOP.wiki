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
 *  boolean isKMLWorking - true if we are exporting the KML atm false if not.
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

**private Fruit FindClosestFruit(Robot TempRobot)-** This method gets a robot and calculate the distance between that robot to each fruit after calculating it we simply return the fruit with the shortest distance in order to send a robot to him and get more points while we play Automatically.

**public int AutoFindClosestDest(int src , Point3D p)-** This method gets an integer represents the source node ID and a point 3d  This method idea is to return the closest fruit's dest node to the given src after that we can send a robot to that location in order to get as many points as possible.

**private void RobotInitAuto (game_service game)-** This Method called if you choose Create Auto game on the menu bar. The idea behind this method is to initialize the robots at the positions that we get from the server.

**public int NodeCloseToFruit (Fruit f)-** This method gets a fruit and return an integer represents the closest Node key  to the fruit that was given.

**private void CreateCustom() -** This function called upon clicking CreateCustom on the menu bar First we open a dialog box to ask the scenario number , We send the number to the server and initialize the graph with the server given values The difference between Create Auto and Custom is mostly that here we ask the player Where he wants to place the robots and place them as he desire.

**private void RobotInit(game_service game)-** This method called when a player create a custom game, we simply gets the robots values from the server and then we ask the player where he wants to insert the robots.

**private void FruitInit(game_service game)-** This method gets the current running game and simply checks the fruits locations and paint them on the GUI while adding them to our fruits list.

**public static boolean isKMLWorking()-**This method check if we are already writing to a KML file.
**int getMC()-** returns the MC number of the graph.

**public static void startKML(String file_name)-** Receives from the current running thread the order to create a new KML file.

**private double scale(double data, double r_min, double r_max,double t_min, double t_max)-** This method converts x and y coordinates to frames.

**public int FindClosestDest (int src , Point3D p)-** This method finds the closest dest node to a given source node and a point.

**public int FindClosestSrcToFruit (Point3D p)-** This method gets a fruit locations and return an integer represents the closest source node's  key to this fruit based on distance.

**public int FindClosestSrc (Point3D p)-** This method gets a locations and return an integer represents the closest source node's  key to this fruit based on distance. This method smiler to the above one but used for manual game and the point here is where the player prest with the mouse.

**public Robot FindClosestRobot (Point3D p)** This method gets a point and returns the closest robot to that point. It created to get the Robot when you prees on him with the mouse to use him.

**public Robot clickOnce(Robot currentRobot,Point3D p)-** This method called upon one clicked, her job is to return the robot you clicked on while you play the game manually.

**public void clickTwice(Robot currentRobot,Point3D p,int src)-** This method sets the robot you already picked his new destination.

**mouseEntered,mouseExited,mousePressed,mouseReleased-** Auto Generated methods from implementing MouseListener.

**public void actionPerformed(ActionEvent e)-** This method determine what you clicked on the menu bar and send you to the correct method after clicked.

**public void UpdateRobots(game_service game) -** This function purpose is to update the robots locations and paint all the time. It also saves them positions in order to export that later to the KML.

**public void run()-** The Thread running functions, responsible to decide if the game is auto or manual and keep refreshing the GUI.

