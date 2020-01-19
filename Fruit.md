# Fruit
#### * This class represents the Fruits of the game.
#### * © authors: Zohar and Lidor.

Each Fruit has some self fields:
* Point3D pos-  represents the location of the Robot(Point3D holds x,y,z values).
* int value - represents the points you get if you pick this fruit.
* int type- there are two types 1 and -1 , 1 means you can pick this fruit from a higher vertex to lower one and -1 represents the opposite. 
* node_data src - holds the source node of the fruit.
* node_data dest- holds the destination node of the fruit.
* edge_data edge - holds the specific edge that our fruit stands on.
* boolean rot - rot means robot on the move , of a robot on the move to this fruit we don't want to send more robots to this fruit.

The class has two kind of constructors:

**1. Default one -public Fruit() -** sets all values to zeros and null.

**2. Specific one - Fruit(int val,int type, Point3D pos, edge_data edg)-** sets the input values as the robot values.

#### Other functions:

**initFruit(String g)-** This  method gets a String from a json file which will be usually sent from the game server and builds a Fruit with the values it gets from the server.

**The other functions of the class are simply getters and setters of the Robots values.**