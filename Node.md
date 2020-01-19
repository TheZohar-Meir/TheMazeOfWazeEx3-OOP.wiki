# Node
#### * This class represents the vertexes of the Graph.
#### * The class implements node_data interface and java's Serializable interface. 
#### * © authors: Zohar and Lidor.

Each Node has some self fields:
* Point3D location -  represents the location of the Node (Point3D holds x,y,z values).
* int key- represents the key of the Node (will be used on the HashMap). 
* int tag - simply int that works the same as boolean but has 3 options (0-White,1-Grey,2-Black) it will be used on the algorithms class.
* double weight - represents the "time" it takes to get to this Node withing a specific thrill (will be explained on Graph_Algo)
* String info - simply string to hold data, also used on algorithm class.

The class has two kind of constructors:

**1. Default one -public Node() -** sets all values to zeros and null.

**2. Specific one - Node(int key,double weight, Point3D point)-** sets the input values as the edge values.

#### Other functions:

**getKey()-** return an int that represents this Node key.

**getLocation()-** return a Point3D that represents this Node location.

**getTag()-** return an int that represents this edge Tag.

**getWeight()-** return a double that represents this Node weight(time to travel).

**getInfo()-** return a string that represents this Node info (will be used at algorithm class).

**Each of the above has also a set functions that gets as an input int / double / string / Point3D (fit respectively) the set the edge values.**