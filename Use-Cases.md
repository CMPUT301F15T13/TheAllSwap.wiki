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