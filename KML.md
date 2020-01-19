# KML
#### * This class create a new KML file for our game.
#### * After creating this file we save it in our project KML_Auto_Scenario folder double clicking it will lunch Google Earth and display the movement of our robots and graphs for each level you played. 
#### * © authors: Zohar and Lidor.


* This class has one private field:

**Current_time -** Simply holds the current time.

#### Functions:

**public static String CreatNewKMLFile(String recivedName, int Senerio_number)-** receive the file name and creates a kml file with the given name and the scenario number you entered.

**public static void Write_Data(String recivedName, double x, double y, String Object_type, long TimeToEnd)-** This function writes to an existing KML file. x - Object x value. ,  y - Object y value , Object_type - the written object type: in order to give specific icon to every type of object, timeToEnd - helps to write the correct timeSpan for this object. we throw FileNotFoundException - if "recivedName" does not exists.

**public static void close_KML(String recivedName) throws IOException-** This function close the file "recivedName" as KML file. recivedName - To know which KML file to close. IOException if file "recivedName" does not start with the proper KML file deceleration.

