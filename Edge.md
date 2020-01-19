# Edge
#### * This class represents the edges of the Graph.
#### * The class implements edge_data interface and java's Serializable interface. 
#### * © authors: Zohar and Lidor.

Each Edge has some self fields:
* int src - represents the source of the edge.
* int dest - represents the destination of the edge. 
* int tag - simply int that works the same as boolean but has 3 options (0-White,1-Grey,2-Black) it will be used on the algorithms class.
* double weight - represents the "time" it takes to get from each source node to his destination with the use of this edge.
* String info - simply string to hold data, also used on algorithm class.

The class has two kind of constructors:

**1. Default one -public Edge() -** sets all values to zeros and null.

**2. Specific one - Edge(int src, int dest, double weight)-** sets the input values as the edge values.

#### Other functions:

**getSrc()-** return an int that represents this edge source Node.

**getDest()-** return an int that represents this edge detestation Node.

**getTag()-** return an int that represents this edge Tag.

**getWeight()-** return a double that represents this edge weight(time to travel).

**getInfo()-** return a string that represents this edge info (will be used at algorithm class).

**Each of the above has also a set functions that gets as an input int / double / string (fit respectively) the set the edge values.**
