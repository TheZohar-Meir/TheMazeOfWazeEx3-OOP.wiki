# DB_2Server
#### This Class represents a simple DB connection.
#### This class gives us the ability to upload our game scores and presents our position according to our class mates scores.
#### * © authors: Zohar and Lidor.

This Clsas has only one private field named LevelCase its an ArrayList that holds the level's cases.

The class has one kind of constructors:

**1. Default one -public DB_Reader() -** simply adds the level cases to the ArrayList.



#### Other functions:

**String PrintDataFromServer(int id)-** simply prints all the games as played by the users (in the database).


**String UsersAttempts(int Id_number)-** - This method presents the scores achieved by all of our class mates.

**boolean underMaxMoves(int moves,int level)-** -  This methods checks if you passes the level requirements.

** boolean allUsers(int level)-** This Method checks if there is a case you need to pass,For example level 2 has no standarts to pass unlike 1 and 3.

