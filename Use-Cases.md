## Exception Paths
|Name|Exception Path|
|----|--------------|
|EP1|1.There are no item found 
|   |1.1 System displays to user “No Item to display”|
|EP2|1.Server is down
|   |1.1 System displays to user "Cant connect to server"*|

## Use Cases
|UC1|   |
|---|---|
|Use case name:| Create item while offline 
|Triggering event:|User wants to create items while offline
|Brief description:|Allows user to create items while offline.
|Actors:|User, system, server
|Preconditions:|Server must be offline.
|Postconditions:|user can create item while offline.
|Input:|User input new item details to the system.
Output:|System saves new item details locally.
Normal Execution Path|1. User opens create item page with internet is off
||2. System loads list of item details for user to modify
||3. User setup the details of the item and confirm for the changes.
||4. System save item information locally.
Test Description| Tests after adding new item without internet connection.
||Tests adding item is saved locally.
Test Source |[AddItemTest]() 

|UC2|   |
|---|---|
|Use case name:| Check if offline created item is successfully pushed.
|Triggering event:|internet reconnected with offline item created.
|Brief description:|user can created an item offline and when internet is back the item will be pushed through internet
|Actors:|User, system, server
|Preconditions:|server should be switched off then create item and on for item push.
|Postconditions:|user can create item while offline.
|Input:|Offline created item.
Output:|New created item will be shown in the browse item page.
Normal Execution Path|1. UC#1 works
||2. Server reconnected.
||3. User can browse new item 
Test Description| Tests after adding new item without internet connection
||Tests reconnect internet get new item.
Test Source |[Re connection item push test](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/OfflineUserActivityTest.java) 

|UC3|   |
|---|---|
|Use case name:| Create trade while offline 
|Triggering event:|User wants to create trades while offline
|Brief description:|Allows user to create trades while offline.
|Actors:|User, system, server
|Preconditions:|Server must be offline.
|Postconditions:|user can create trades while offline.
|Input:|User input a new trade application and expense information to the system.
Output:|System saves new trades information locally.
Normal Execution Path|1. User opens create a trade page with internet is off
||2. System loads list of trades application and expense for user to modify
||3. User setup the details of the trades and confirm for the changes.
||4. System save trades information locally.
Test Description| Tests after adding trades without internet connection.
||Tests adding trades are saved locally.
Test Source |[AddTradesTest]() 

|UC4|   |
|---|---|
|Use case name:| Check if offline created trades are successfully pushed.
|Triggering event:|internet reconnected with offline trades created.
|Brief description:|user can created an trade offline and when internet is back the item will be pushed through internet
|Actors:|User, system, server
|Preconditions:|server should be switched off then create trades and on for item push.
|Postconditions:|user can create trades while offline.
|Input:|Offline created trades.
Output:|New created trades will be shown in the browse trading page.
Normal Execution Path|1. UC#3 works
||2. Server reconnected.
||3. User can browse new trades. 
Test Description| Tests after adding new trades without internet connection
||Tests reconnect internet get new trades.
Test Source |[Re connection trades push test](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/UserOfflineTradingTest.java) 

|UC4|   |
|---|---|
|Use case name:| browse cached list of inventory.
|Triggering event:|User enter the pre-browsed list of friends' inventory.
|Brief description:|user can browse the inventories of friends that I previously looked at.
|Actors:|User, system
|Preconditions:|User have previously browsed friends' inventory.
|Postconditions:|user can browse cached friends' inventory.
|Input:|User watched some friends' inventory.
Output:|pre-browsed list of friends' inventory is non-empty.
Normal Execution Path|1. User watch a list of friends inventory
||2. System saves the list of inventory.
||3. User enter the pre-browsed friends' inventory
||4. System lists the cached inventory. 
Test Description| Tests after browsing the friends' inventory, test if cached list is same as those browsed before.
Test Source |[Pre-browsed friends' inventory list]() 