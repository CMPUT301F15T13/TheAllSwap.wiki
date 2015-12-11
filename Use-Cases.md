## Exception Paths
|Name|Exception Path|
|----|--------------|
|EP1|1.There are no items found 
|   |1.1 System displays to user “No Item to display”|
|EP2|1.Server is down
|   |1.1 System displays to user "Cant connect to server"*|

## Use Cases
|UC1|US09.01.01|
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
Test Source |[AddItemTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/OfflineUserActivityTest.java) 

|UC2|US09.01.01|
|---|---|
|Use case name:| offline created item is successfully pushed.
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

|UC3|US09.02.01|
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
Test Source |[AddTradesTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/UserOfflineTradingTest.java) 

|UC4|US09.02.01|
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

|UC5|US09.03.01|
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

|UC6|US06.01.01|
|---|---|
|Use case name:| Optionally attach photographs of items.
|Triggering event:|User wants to attach photographs of items.
|Brief description:|User can optionally attach photographs while uploading items.
|Actors:|User, system
|Preconditions:|User enter the upload item activity.
|Postconditions:|User can attach photographs optionally.
|Input:|Optionally attach photographs of items.
Output:|The photographs are attached to items.
Normal Execution Path|1. User selects photographs from the local dictionary.
||2. User selects which item to attach.
||3. System searches for the item.
||4. System attaches photographs to that item. 
Test Description| Test if photographs have been attached to items.
Test Source |[PhotographsOfItemsTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/PhotographsOfItemsTest.java) 

|UC7|US06.02.01|
|---|---|
|Use case name:| View any attached photographs for an item.
|Triggering event:|User wants to view the attached photographs for an item.
|Brief description:|User can view any attached photographs for an item.
|Actors:|User, system
|Preconditions:|User uploads photographs for an item.
|Postconditions:|User can view the attached photographs.
|Input:|User selects an item to view.
Output:|The attached photographs have been shown.
Normal Execution Path|1. User selects an item from inventory.
||2. System searches for the item.
||3. System reads the attached photographs.
||4. User sees the attached photographs. 
Test Description| Test if the photographs have been correctly shown.
Test Source |[PhotographsOfItemsTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/PhotographsOfItemsTest.java) 

|UC8|US06.03.01|
|---|---|
|Use case name:| Delete any attached photographs for an item.
|Triggering event:|User wants to delete the attached photographs for an item.
|Brief description:|User can delete any attached photographs for an item.
|Actors:|User, system
|Preconditions:|User uploads photographs for an item.
|Postconditions:|User can delete the attached photographs.
|Input:|User selects photographs for an item to delete.
Output:|The attached photographs have been deleted.
Normal Execution Path|1. User selects an item from inventory.
||2. System searches for the item.
||3. System deletes the attached photographs.
||4. User can not see the attached photographs. 
Test Description| Test if the photographs have been correctly deleted.
Test Source |[PhotographsOfItemsTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/PhotographsOfItemsTest.java) 

|UC9|US06.04.01|
|---|---|
|Use case name:| Check if receipt image files are under 65536 bytes in size.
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
Test Source |[PhotographsOfItemsTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/PhotographsOfItemsTest.java) 

|UC10|US06.05.01|
|---|---|
|Use case name:| Enable/disable photograph download.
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
Test Source |[PhotographsOfItemsTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/PhotographsOfItemsTest.java) 

|UC11|US10.01.01|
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

|UC12|US10.02.01|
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
||2. System searches for user's information.
||3. System changes the corresponding edited profile information.
||4. User's profile has been edited.
Test Description| Test if user's name has been edited.
Test Source |[ConfigurationTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/ConfigurationTest.java) 

|UC13|US04.02.01|
|---|---|
|Use case name:| User proposing a trade with a friend.
|Participating Actors:|User and friend.
|Goal:|To make a trade between two people.
|Trigger:|User decides to create a trade offer.
|Preconditions:|User has item being offered and friend has the desired item(s).
|Postconditions:|The trade proposal is created.
Basic Flow: |1. User chooses to make a new trade with a friend.
||2. System presents the items that both parties have to trade.
||3. User wants to look at their own items.
||4. System returns which items the user has.
||5. User chooses which item they would like to trade.
||6. System marks item as "to be traded".
||7. User wants to look at friend's items.
||8. System returns which items the friend has.
||9. User selects which items (or none) that they would like.
||10. System marks item(s) as "to be traded".
||11. User confirms trade offer.
||12. System sends offer to friend.
Test Source |[hasItem test, to be traded test](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/TradeItemsTest.java) 

|UC14|US04.02.01|
|---|---|
|Use case name:| User is notified of trade offers.
|Participating Actors:|User.
|Goal:|Notification to user is sent when offer is made.
|Trigger:|A borrower makes an offer.
|Preconditions:|Borrower has made an offer.
|Postconditions:|User is notified of the offer.
Basic Flow: |1. User checks for notifications.
||2. System returns trade offer from borrower.
Test Source |[isNotified test, notify test](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/TradeItemsTest.java)

|UC15|US04.03.01|
|---|---|
|Use case name:| User can accept or decline trade offer.
|Participating Actors:|User and borrower.
|Goal:|User accepts or declines the offer.
|Trigger:|User was notified of an offer.
|Preconditions:|Borrower has made an offer and the user was notified.
|Postconditions:|User has accepted or declined the offer.
Basic Flow: |1. User requests information of trade offer.
||2. System returns the details of the offer.
||3. User chooses to accept or decline.
||4. System registers choice and sends notification to borrower.
Test Source |[isAccepted test, acceptOffer test](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/TradeItemsTest.java)

|UC16|US04.04.01|
|---|---|
|Use case name:| User can propose counter-offer after declining initial offer.
|Participating Actors:|User and borrower.
|Goal:|User can modify decline offer.
|Trigger:|User declined previous offer but wants to counter-offer.
|Preconditions:|User declined original offer.
|Postconditions:|Borrower is notified of new offer.
Basic Flow: |1. User declines offer.
||2. System queries whether the user would like to make a counter-offer.
||3. User chooses yes.
||4. System returns trade window with original offer items.
||5. User changes their or the borrower's item(s) in the offer.
||6. System checks that these items exist and marks them for trade.
||7. User confirms new offer proposal.
||8. System sends notification to borrower of new offer.
Test Source |[addItem test, deleteItem test](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/TradeItemsTest.java)

|UC17|US04.05.01|
|---|---|
|Use case name:| User can edit trade.
|Participating Actors:|User and friend.
|Goal:|When making an offer or counter-offer the user can edit the trade.
|Trigger:|User is making an offer or counter-offer.
|Preconditions:|An offer or counter-offer was being made.
|Postconditions:|The trade has been edited.
Basic Flow: |1. User chooses to edit trade (adding/removing items from either owner or borrower).
||2. System checks that items exist in either the user's or friend's inventory. Items in user's inventory that are not shared can still be viewed and added, un-shared items do not appear in friend's inventory.
||3. User confirms choices.
||4. System modifies the old deal.
Test Source |[addItem test, deleteItem test](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/TradeItemsTest.java)

|UC18|US04.06.01|
|---|---|
|Use case name:| User can delete trade while composing offer or counter-offer.
|Participating Actors:|User.
|Goal:|Offers and counter-offers can be deleted.
|Trigger:|An offer or counter-offer was being proposed and the user chooses to delete it.
|Preconditions:|User was making an offer or counter-offer.
|Postconditions:|Offer/counter-offer is deleted.
Basic Flow: |1. User chooses to delete offer/counter-offer being made.
||2. System deletes the offer/counter-offer.
Test Source |[deleteOffer test](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/TradeItemsTest.java)

|UC19|US04.07.01|
|---|---|
|Use case name:| When deal is accepted both borrower and owner are emailed relevant information.
|Participating Actors:|User and friend.
|Goal:|User and friend are notified of accepted trade and relevant information.
|Trigger:|An offer has been made to the user.
|Preconditions:|An offer was made.
|Postconditions:|Borrower and owner are notified and emailed appropriate information.
Basic Flow: |1. User chooses to accept the trade.
||2. System prompts user for any extra comments on continuing the trade.
||3. User chooses to add comments or not and confirms acceptance.
||4. System sends an email to both borrower and owner with relevant information.
Test Source |[notify test](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/TradeItemsTest.java)

|UC20|US04.08.01|
|---|---|
|Use case name:| User can browse all past and current trades involving them.
|Participating Actors:|User.
|Goal:|For the user to browse all current and past trades they were involved in.
|Trigger:|User wishes to see deal history.
|Preconditions:|User has been involved in trade deals.
|Postconditions:|Use can see all past and current trades involving them.
Basic Flow: |1. User asks system for past and current trade deal information.
||2. System returns trade deals the user has been or is involved in.
||3. User selects specific deal.
||4. System returns relevant information to that deal.
Test Source |[viewHistory test](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/TradeItemsTest.java)

|UC21|US04.09.01|
|---|---|
|Use case name:| User can browse all trades they were involved in and offered.
|Participating Actors:|User.
|Goal:|User can see all trades they were involved in or offered.
|Trigger:|User wishes to see deal/offer history.
|Preconditions:|User has been involved in trade deals or offers.
|Postconditions:|Use can see all relevant information for trade deals and offers.
Basic Flow: |1. User asks system for past and current trade deal information as well as offers.
||2. System returns the relevant information on offers and trades.
||3. User selects a trade or offer.
||4. System returns the relevant information from that trade or offer.
Test Source |[viewHistory test](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/TradeItemsTest.java)

|UC22|US02.02.01|
|---|---|
|Use case name:|Add Friend
|Triggering event:|User wants to add a friend
|Brief description:|Allows user to add a friend
|Actors:|User, system, server
|Preconditions:|User must have an account
|Postconditions:|User can add a friend
|Input:|User inputs a friend to add
Output:|Friend is added to account and system confirms it
Normal Execution Path|1. User opens friends page
||2. System loads list of friends from server
||3. User enters the name of the friend and confirms
||4. System sends name to server
||5. Server adds friend to profile.
Test Description| Tests to see that the friend was added successfully
Test Source|[FriendsTest](https://github.com/CMPUT301F15T13/TheAllSwap/tree/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/FriendsTest.java) 

|UC23|US02.03.01|
|---|---|
|Use case name:|Remove Friend 
|Triggering event:|User wants to remove a friend
|Brief description:|Allows user to remove a friend
|Actors:|User, system, server
|Preconditions:|User must have an account and at least one friend added
|Postconditions:|User can remove a friend
|Input:|User inputs a friend to remove
Output:|System confirms friend is removed
Normal Execution Path|1. User opens friends page
||2. System loads list of friends from server
||3. User enters the name of the friend and confirms
||4. System sends name to server
||5. Server removes friend from profile
Test Description| Tests to see that the friend was removed successfully
Test Source|[FriendsTest](https://github.com/CMPUT301F15T13/TheAllSwap/tree/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/FriendsTest.java) 

|UC24|US02.04.01|
|---|---|
|Use case name:|Create a profile
|Triggering event:|User wants to create an account to use the service
|Brief description:|Allows user to create a profile
|Actors:|User, system, server
|Preconditions:|User must be online
|Postconditions:|User can create a profile
|Input:|User inputs profile information (contact info, city)
Output:|Server creates profile
Normal Execution Path|1. User selects new profile page
||2. System loads page from server and displays it
||3. User inputs information required
||4. System sends data to server
||5. Server creates profile
Test Description| Tests to see that the profile was created successfully
Test Source|[ProfileTest](https://github.com/CMPUT301F15T13/TheAllSwap/tree/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/ProfileTest.java) 

|UC25|US02.05.01|
|---|---|
|Use case name:|View a profile
|Triggering event:|User wants to view a profile
|Brief description:|Allows user to view a profile
|Actors:|User, system, server
|Preconditions:|Profile must exist
|Postconditions:|User can view a profile
|Input:|User enters the name of a profile to view
Output:|System displays profile
Normal Execution Path|1. User enters profile name
||2. System loads profile from server or cache and displays it
Test Description|Tests to see that the profile is loaded
Test Source|[ProfileTest](https://github.com/CMPUT301F15T13/TheAllSwap/tree/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/ProfileTest.java) 

|UC26|US03.01.02|
|---|---|
|Use case name:|Search/browse friend's inventory by category
|Triggering event:|User wants to search/browse the inventory of a friend by category
|Brief description:|Allows user to search/browse the inventory of a friend by category
|Actors:|User, system, server
|Preconditions:|User's profile must exist with friend added
|Postconditions:|User can browse friend's inventory by category
|Input:|User chooses a category
Output:|System displays inventory by category
Normal Execution Path|1. UC25 is completed
||2. User chooses category
||3. System filters inventory by category
Test Description| Tests to see that the inventory is filtered by category
Test Source|[SearchInventoryTest](https://github.com/CMPUT301F15T13/TheAllSwap/tree/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/SearchInventoryTest.java)

|UC27|US03.01.03|
|---|---|
|Use case name:|Search inventory by textual query
|Triggering event:|User wants to search the inventory of a friend by textual query
|Brief description:|Allows user to search the inventory of a friend by textual query
|Actors:|User, system, server
|Preconditions:|User's profile must exist with friend added
|Postconditions:|User can search by textual query
|Input:|User enters a textual query
Output:|System displays result of text search of inventory
Normal Execution Path|1. UC25 is completed
||2. User enters query
||3. System filters inventory by query
Test Description|Tests to see that the inventory is filtered by textual query
Test Source|[SearchInventoryTest](https://github.com/CMPUT301F15T13/TheAllSwap/tree/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/SearchInventoryTest.java)

|UC28| US01.02.01, US01.03.01 |
|---|---|
|Use case name:| View item or items in personal inventory
|Triggering event:| Owner wants to view list of items in his/her inventory and be able to see details of some items.
|Brief description:| Allows user to view all items contained in their own inventory and to view details of specific items.
|Actors:|User, system
|Preconditions:| User wants to view inventory
|Postconditions:| Inventory information displayed on view
|Input:| User requests inventory view through pressing button on UI
|Output:| List of items in inventory displayed on screen, details of selected item displayed if applicable
|Normal Execution Path|1. User opens view inventory page
||2. System displays list of items to screen
||3. User can select item
||4. System displays additional item details underneath on same screen. User can continue scrolling and viewing other inventory items.
|Test Description| Tests information retrieved from Inventory
|| Tests that you can view your own un-shared items in Inventory
Test Source |[InventoryTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/InventoryTest.java) 

|UC29| US01.01.01, US01.07.01 |
|---|---|
|Use case name:| Add item to inventory
|Triggering event:| Owner wants to add an item to inventory.
|Brief description:| Allows user to easily add new items to their inventory
|Actors:|User, system
|Preconditions:| User wants to add an item to inventory
|Postconditions:| Inventory updated with new item added
|Input:| Button pressed to navigate to add item screen
|Output:| new item added to inventory. Leaves add item screen.
|Normal Execution Path|1. User opens view inventory page
||2. Users presses add item button
||3. User enters name of new item. User may also add other details now or later. (Does not require a lot of input to create an item. An easy few clicks process.)
||4. User presses confirm add button. System adds item to inventory.
|Test Description| Tests items are added to inventory
Test Source |[InventoryTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/InventoryTest.java) 

|UC30| US01.04.01, US01.01.01, US01.06.01 |
|---|---|
|Use case name:| Edit item in inventory
|Triggering event:| Owner wants to edit an item in inventory.
|Brief description:| Allows user to change information stored about an item in inventory
|Actors:|User, system
|Preconditions:| User wants to change details about an item. Item exists in inventory.
|Postconditions:| Item information changed in inventory.
|Input:| New information added to edit item screen fields.
|Output:| Information in item changed. Details in inventory view for item changed to new values.
|Normal Execution Path|1. User opens view inventory page.
||2. Users opens edit item page.
||3. User enters any changes to details about an item. As part of these details a user can set an item to have one of ten categories. Presses confirm.
||4. System changes item information.
|Test Description| Tests ability to change item information in inventory.
Test Source |[InventoryTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/InventoryTest.java) 

|UC31| US01.05.01 |
|---|---|
|Use case name:| Delete item from inventory
|Triggering event:| Owner wants to delete an item from inventory.
|Brief description:| Allows user to delete an item from their inventory.
|Actors:|User, system
|Preconditions:| User wants to remove an item from inventory. Item to remove exists in inventory.
|Postconditions:| Item no longer exists in inventory.
|Input:| Item to delete
|Output:| Inventory without item in it.
|Normal Execution Path|1. User opens view inventory page.
||2. Users selects item to delete. 
||3. User presses delete button. Clicks yes on confirm dialog.
||4. System removes item from inventory.
|Test Description| Tests removal from inventory.
Test Source |[InventoryTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/InventoryTest.java)

|UC32| US13.01.01 |
|---|---|
|Use case name:| Clone Item from another user's inventory
|Triggering event:| Owner wants to clone an item her/she also owns in friend's inventory
|Brief description:| Allows user to add an item to their inventory with an identical profile to an existing item. This allows a user to add the same item without re-entering all the information.
|Actors:|User, Friend, System
|Preconditions:| User wants to copy an item in a friend's inventory into their own.
|Postconditions:| Item exists in both inventories. (User and Friend)
|Input:| Select existing item to clone.
|Output:| User's inventory with cloned item in it.
|Normal Execution Path|1. User opens view friend's inventory page. (Can be done either through Friends page or item search)
||2. Users selects item to clone with long click. 
||3. User presses clone item.
||4. System adds item with identical fields to user's inventory.
|Test Description| Tests item added successfully and Item is actually copy of cloned item.
Test Source |[InventoryTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/InventoryTest.java)

|UC33| US12.01.01 |
|---|---|
|Use case name:| View app top traders
|Triggering event:| User selects top traders menu in trade hub. 
|Brief description:| A list of all other traders/borrowers are displayed in order of number of successful trades (current, in-progress, and complete)
|Actors:|User, Server, System
|Preconditions:| At least one active user to display. Otherwise display a message saying no active users. 
|Postconditions:| List of traders displayed are in order of number of successful trades.
|Input:| Navigation to top traders view. 
|Output:| List of traders displayed in order. 
|Normal Execution Path|1. User opens trade hub page.
||2. Users selects top traders button. 
|Test Description| Tests content of ListView is in order and not empty. 
Test Source |[TradeTest](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/TheAllSwap/app/src/androidTest/java/com/example/qyu4/theallswap/InventoryTest.java)
