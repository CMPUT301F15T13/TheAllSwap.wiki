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

|UC5|   |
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

|UC6|   |
|---|---|
|Use case name:| Photographs of Items - Optionally attach photographs of items.
|Triggering event:|User wants to attach photographs of items.
|Brief description:|User can optionally attarch photographs while uploading items.
|Actors:|User, system
|Preconditions:|User enter the upload item activity.
|Postconditions:|User can attach photographs optionally.
|Input:|Optionally attach photographs of items.
Output:|The photographs are attached to items.
Normal Execution Path|1. User selects photographs from the local dictionary.
||2. User selectes which item to attach.
||3. System searches for the item.
||4. System attaches photographs to that item. 
Test Description| Test if photographs have been attached to items.
Test Source |[PhotographOfItemsTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/PhotographOfItemsTest.java) 

|UC7|   |
|---|---|
|Use case name:| Photographs of Items - View any attached photographs for an item.
|Triggering event:|User wants to view the attached photographs for an item.
|Brief description:|User can view any attached photographs for an item.
|Actors:|User, system
|Preconditions:|User uploads photographs for an item.
|Postconditions:|User can view the attached photographs.
|Input:|User selects an item to view.
Output:|The attached photographs have been shown.
Normal Execution Path|1. User selects an item from inventory.
||2. System seraches for the item.
||3. System reads the attached photographs.
||4. User sees the attached photographs. 
Test Description| Test if the photographs have been correctly shown.
Test Source |[PhotographOfItemsTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/PhotographOfItemsTest.java) 

|UC8|   |
|---|---|
|Use case name:| Photographs of Items - Delete any attached photographs for an item.
|Triggering event:|User wants to delete the attached photographs for an item.
|Brief description:|User can delete any attached photographs for an item.
|Actors:|User, system
|Preconditions:|User uploads photographs for an item.
|Postconditions:|User can delete the attached photographs.
|Input:|User selects photographs for an item to delete.
Output:|The attached photographs have been deleted.
Normal Execution Path|1. User selects an item from inventory.
||2. System seraches for the item.
||3. System deletes the attached photographs.
||4. User can not see the attached photographs. 
Test Description| Test if the photographs have been correctly deleted.
Test Source |[PhotographOfItemsTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/PhotographOfItemsTest.java) 

|UC9|   |
|---|---|
|Use case name:| Photographs of Items - Check if receipt image files are under 65536 bytes in size.
|Triggering event:|System checks receipt image files.
|Brief description:|System can check if receipt image files are under 65536 bytes.
|Actors:|System
|Preconditions:|Image files are saved in system.
|Postconditions:|System can check and ignore oversized image files.
|Input:|Image files are saved in system.
Output:|All uploaded oversized image files have been ignored.
Normal Execution Path|1. System check the uploaded image file.
||2. System checks the size of the image file.
||3. System deletes the oversized image file.
Test Description| Test if system ignores the oversized image files while uploading.
Test Source |[PhotographOfItemsTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/PhotographOfItemsTest.java) 

|UC10|   |
|---|---|
|Use case name:| Photographs of Items - Enable/disable photograph download.
|Triggering event:|User wants to enable/disable photograph download.
|Brief description:|User can enable/disable photograph download.
|Actors:|User, system, borrower
|Preconditions:|User uploads photographs for an item.
|Postconditions:|User can enable/disable photograph download.
|Input:|User selects photographs for an item to enable/disable download.
Output:|The selected photographs for an item is enabled/disabled download.
Normal Execution Path|1. User selects photographs for an item.
||2. System searches for the selected item.
||3. User chooses to enable/disable photograph download.
||4. System enable/disable the download option of the photograph.
||5. Borrower can/can't download photographs of that item.
Test Description| Test if system is able to download images once the download option has been disabled.
Test Source |[PhotographOfItemsTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/PhotographOfItemsTest.java) 

|UC11|   |
|---|---|
|Use case name:| Configuration - Specify if the images have been downloaded or not.
|Triggering event:|User wants to specify if he/she downloads images or not.
|Brief description:|User can specify if he/she downloads images or not.
|Actors:|User, system
|Preconditions:|User downloads photographs for an item.
|Postconditions:|User can specify if he/she downloads images or not.
|Input:|User downloads images.
Output:|The images have been downloaded.
Normal Execution Path|1. User selects images to download.
||2. System downloads the selected images.
||3. System checks if the images have been download.
||4. User knows the images have been successfully downloaded.
Test Description| Test if system has the downloaded images in local dictionary.
Test Source |[ConfigurationTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/ConfigurationTest.java) 

|UC12|   |
|---|---|
|Use case name:| Configuration - Edit user profile.
|Triggering event:|User wants to edit his/her profile.
|Brief description:|User can edit his/her profile.
|Actors:|User, system
|Preconditions:|User has his/her profile in system.
|Postconditions:|User can edit his/her profile.
|Input:|User edits his/her profile.
Output:|The profile has been edited.
Normal Execution Path|1. User enters the new information of his/her profile.
||2. System searchs for user's information.
||3. System changes the corresponding edited profile information.
||4. User's profile has been edited.
Test Description| Test if user's name has been edited.
Test Source |[ConfigurationTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/ConfigurationTest.java) 