# Welcome to CMPUT301F15T13 Group!

## Project Part 3
### 1. Requirements Specification:
* Object-Oriented Analysis and Design:
  * Document your initial object-oriented analysis and design using a UML class diagram (or diagrams), focusing on the most important anticipated classes, interfaces, and relationships. Include detail on key attributes and methods. Include **notes on the use of design patterns among the classes**. Add notes if the purpose of a class or interface is likely not clear to an outsider. The diagram(s) may be reverse engineered from the code, but must be edited, arranged, and selective (not a raw dump). The diagram(s) must be neat and tidy, and drawn well using tools like eUML2 and dia and embedded as image(s) in your team wiki. The diagram(s) will likely evolve.

*  **[UML Class diagram](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/docs/ProjectPart3UML.png)**

### 2. Address FeedBack:
* - it is a little undefined how the view will perform the inventory search. But, I assume that is because it was not known how the server will work.
* - a user password is not needed
* - your user and trade classes are doing a lot of work.
* + I don't see counter trade methods for trades
* + I don't see classes/methods for viewing trade history
* + I don't see a setting for the user profile to turn on/off manual image download

OOD: good 2/4 -- some inconsistencies (the + points noted above)

* 1. InternetController is created for searching part works, but it's not fully polished
* 2. user password is deleted, but we decide to keep the login page. User can login with his or her user name. We assume that multiple user can login on a same cell phone.
* 3. User and Trade class are not doing that much instead of having the getter and setter methods. All the data control methods are in the controller. And we are adding all the data manipulating methods in Controller part. For now, in the code part I have UserController and InventoryController.
* 4. For now, I'm adding a TradeController file to control counter trade. In the  Trade class there are two attributes handling the counter trade: 
      * a. ownerId: only a owner can accept or decline a trade.
      * b. ownerAcceptTrade: showing the status of the trade. Once owner accept the trade the status will be true and TradeController will call the swap                     method.
* 5. UserHistory class is added. A User class has TradeHistory object.
* 6. Add a ImageController to handle 'As a borrower, if photo downloads are disabled, I want the option of manually choosing inventory photos to download.'. In the ViewFriendInventory activity, it has ImageController to handle if borrower wants to download the image or not

