# Outline
## User, Player and Premium Player
User as in abstract class which stores the id and username and also implements the IComparbable interface to use the CompareTo method . The Player class
inherits from user and includes highScore and hoursPlayed. PremiumPlayer inherits from PLayer and includes subscriptionType. All classes include multiple constructers with various different signatures and each overrides to toString().
## PlayerList
PlayerList is the largest class which handles the management of the list of players. 
### AddPlayer
It does by having method AddPLayer() which requires inputs from the user to declare a username and id and to check if the player is premium. The list is then searched to check if the id entered is unique, if so then player is then added to the list. If not then the player is not added and appropriate error message is shown. 
### UpdatePlayer
UpdatePlayer() requires the user to specify the id of the Player they would like to update. The list is then searched to check for the Player, if found user prompted to enter new highScore and hoursPlayed which is then updated to the required Player.
### SearchList
SearchList() prompts the user to specify if they want to search by id or username. If id, then SearchbyId is called which sorts the list using a merge sort and then uses a binary search to find the Player with required username. If username is specified, then SearchbyUsername is called which is almost identical except checks for usernames instead.
### PrintList
PrintList() Sorts the list using a merge sort with the highScore in descending order and prints the full list to the console
## Handlers
### JsonHelper
Jsonhelper is a static class with two method ; Save and loading from a file. Saving to the file serilaises the data from a list into a Json file while loading deserilises the file to a list with suitable error handling.
### SearchandSorthelper
SearchandSortHelper is another static method which includes Merge Sort and Binary Search methods. It include 3 Merge Sorts, MergeSortbyId, MergeSortbyUsername and MergeSortbyHighScoreDesc which perform a Merge Sort bases on their names. There are two Binary Searches, one for searching by id and the other for searching by username.
## Exceptions
There are two Custom Exception Classes, being OutOfRange and InvalidInput. OutOfRange is for if the user inputs a value which is inside of specified range and InvalidInput is if user enters an input ( such as yes instead y) which is not valid.
## Interfaces
There is one custom interface, IPLayerService which is implented by PlayerList. It has the methods AddPlayer, SearchList, UpdatePlayer, PrintList. The idea of the interface is too allow for potential more lists created with different objects to keep a level of consistently. 
## Logger
The Logger class is a signleton data structure which has a private constructer and the class can only be called using getInstance(). The class also has a Log method which writes logs of the system actions to a text file


  
