# Overall System Design
## UML Diagram
<img width="707" height="631" alt="image" src="https://github.com/user-attachments/assets/71d15d17-5ba5-45bf-863f-5b6bf146ef0b" />

The above UML diagram shows the full system Architecture. The main design was to include a good range of OOP techniques such as an inheritance, interfaces and polymorphism in order to have a good and efficent code structure. The largest class within this desing (PlayerList) implements 
IPlayerService which signs a contract to implement the methods defined. This design helps keep constincy as another potienal Class (PremiumPlayerList) would also implement Player Service and have the same methods as PlayerList. 


