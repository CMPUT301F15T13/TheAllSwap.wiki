this is project part 2 wiki and Wiki home page will be changed to Part Three.

# Welcome to CMPUT301F15T132 Group!
### JUnit tests are included in the use cases section.
## Project Part 2
### 1. Requirements Specification:
* Describe, using detailed textual use cases, the tasks for completing each type of entry. For each user story in the project description, add a reasonable set of verifying tests. For easier reference (such as in planning), number the use cases and user stories. This information will likely evolve and should be maintained up-to-date in your team wiki. A "surprise" change will be introduced after project part 2. Code is required: write mock jUnit tests for your use cases. It should show the intent of the code to implement the use case. Test values, smoke tests are not enough.

*  **[Use Cases](https://github.com/CMPUT301F15T13/TheAllSwap/wiki/Use-Cases)**

### 2. User Interface Mockup and Storyboard:

* Diagram the layout of your main user interface and major dialogs, with comments describing the important elements. Also, provide one storyboard sequence for a non-trivial but coherent scenario of using your application, with transitions between different states of the user interface, caused by the user manipulating the controls or providing input. Enter this information in your team wiki.

* **[User storyboard](https://github.com/CMPUT301F15T13/TheAllSwap/wiki/Storyboard)**

* **[Mock-ups](https://github.com/CMPUT301F15T13/TheAllSwap/wiki/Mockups)**

### 3. Release Planning:

* Plan the major use cases and user stories that need to be done for project part 4, and what will be deferred until later for project part 5. This plan will likely evolve and should be maintained up-to-date in your team wiki. This will be used to help track progress on completing the requirements.

* **[Releasing Plan](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/docs/CMPUT301%20Release%20Plan.pdf)**
* **[Task to-do list](https://github.com/CMPUT301F15T13/TheAllSwap/wiki/Tentative-release-schedule)**

### 4. Glossary and Information Sources:

*Define any special terminology in the application domain (i.e., not programming terms). Provide a list of useful informational references or links to related or competitive products. Enter this information in your team wiki. Please clearly LICENSE your project.
* **[License Page](https://github.com/CMPUT301F15T13/TheAllSwap/blob/master/LICENSE)**
* **[Glossary](https://github.com/CMPUT301F15T13/TheAllSwap/wiki/Glossary)**

### 4. Address Feedback

* Requirement specification:

1. Satisfactory. It would be useful to associate the use case number from the project page with each of your written use cases. Some of your use cases are missing unit tests.
2. some of the user stories do not have use cases
3. Some of your unit tests are written with many comments and not code. For your
4. unit tests, you do not need working unit tests. You are supposed to write code that looks like it would test what you want. But, your current code says what you want in the comment, instead of in code.
  For example,
  In addItemtest you have;
    public void testNewItemCreated(){
        assertTrue(testIsOffline());
        //TODO: creating item offline;
        //TODO: reconnect internet;
        assertTrue(testIsOnline());
    //TODO: get result while online
    //TODO: check if new result and item created when offline is equal.
    }
    But a unit test should look like:
    public void testNewItemCreated(){
        //TODO: creating item offline;
    Item item = new Item('itemname', 'item detail1', 'other item detail');
    ArrayList<Item> userItems = new ArrayList<Item>();
    userItems.add(item);
    boolean canConnect = NetworkConnector.tryConnect();
    assertFalse(canConnect);
    if (not canConnect) {
      dataStorer.saveItems(userItems);
    }
    assertTrue(dataStorer.getItemNumber(0) == item);
    }

    So, the code above will certainly not run! But, it shows you what the test
    is going to do with your objects. As well, it gives you a rough idea of how
    you may write your code to fulfill the use cases. Since, you have use cases
    per user requirement. (The PhotographsOfItemsTest is a better one compared
    to addItemTest.)

* UI mockup + storyboard:
   -Excellent
   
* Release planning:
   -Good, you need to plan for the remaining use cases too! Also, you may want
   to add in the use case numbers. So, you can refer the task right to
   Dr. Hindle's use case list. Then, if the use cases change during the
   semester you can find which one to update quickly.
   
* Glossary:
   -Excellent