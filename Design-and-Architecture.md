# Overall System Design
## UML Diagram
<img width="707" height="631" alt="image" src="https://github.com/user-attachments/assets/71d15d17-5ba5-45bf-863f-5b6bf146ef0b" />

The above UML diagram shows the full system Architecture. The main design was to include a good range of OOP techniques such as an inheritance, interfaces and polymorphism in order to have a good and efficient code structure. The largest class within this design (PlayerList) implements 
IPlayerService which signs a contract to implement the methods defined. This design helps keep consistency as another potential Class (PremiumPlayerList) would also implement Player Service and have the same methods as PlayerList. 

## Sequence Diagram
<img width="1043" height="663" alt="image" src="https://github.com/user-attachments/assets/7e48db9c-445a-46df-b1cc-f86fea8facf8" />
The above Sequence Diagram shows the process of adding a Player to the PlayerList. As can be seen, when adding a player a logger is used to relay what the system is doing and these logs are stored within a text file. The process also includes a static handler JsonHelper which will Serialise the current list of players and store it within the Json File.



