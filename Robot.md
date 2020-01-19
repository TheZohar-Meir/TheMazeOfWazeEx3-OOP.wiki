# Robot
#### * This class represents the Robots of the game.
 *	One can control the Robots Manually and collect the fruits of the game
 *	One can also run this game Automatically and watch how the game runs the robots
 * 	and collect the fruits.
#### * © authors: Zohar and Lidor.

Each Robot has some self fields:
* Point3D pos-  represents the location of the Robot(Point3D holds x,y,z values).
* int id- represents the Id of the Robot.
* int SrcId - represents the Id of the Robot source node (vertex). 
* double speed- Each robot has the speed he moves , this double represents it.
* node_data src - holds the source node of the robot.
* node_data dest- holds the destination node of the robot.
* edge_data edge - holds the specific edge that our robot stands on.
* boolean moving - if a robot is on the move we change this boolean to true.
* String info - simply string to hold data, also used on algorithm class.

The class has two kind of constructors:

**1. Default one -public Robot() -** sets all values to zeros and null.

**2. Specific one - Robot(int id,Point3D pos,double speed,node_data node)-** sets the input values as the robot values.

#### Other functions:

**RobotFromJSON(String json)-** This  method gets a String from a json file which will be usually sent from the game server and builds a robot with the values it gets from the server.

**The other functions of the class are simply getters and setters of the Robots values.**