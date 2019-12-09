#### Current blog word count: 812

### 8 December 2019
I have updated the final version of the buildDatabase function, or more properly the populateTables function to include populating the bug table with the bugs we have created over the term. After dropping the entire schema on my machine, I opened the index.php in Chrome and was greeted by a login screen. In Workbench it appears that all of the bugs are properly displayed. My day job involves parsing a lot of CSV files, so I have to admit that I was expecting to need to make changes to either function itself or directly to the CSV file but no changes were needed. 

### 1 December 2019
Well, I introduced an inadvertent bug in my code, but Michael caught it. I have made the tiny change that restored functionality. The bug was in the code that resets the bug assignment form. There is a hidden textarea that is only displayed when a bug assignment is being reviewed before saving. This code had either broken when I made changes yesterday or when I was adding additional comments to my code. Unfortunately, the placement of the error prevented the Save Assignment from executing, so it was critical to correct.

In happier news, I finished the Update Bug feature. The only section that I have left is the stretch section where a user can have a bug assignment edited or deleted.

### 30 November 2019
In the past two days I have finished both the assignment function, so the administrator can assign bugs to a user, as well as the first few requirements for the bug editing function. The bug editor allows you to save new bugs as well as retrieve and display bug information from the database. The next steps are: complete the update bug function, which will take the hidden ID input field in order to generate the correct function, and to build a new tab that will pull the user list and then display and allow the administrator to update the bug assignments. We suspect that this will be through changing the end date, which will effectively expire the bug assignment for that user. This last piece is a possible stretch goal, but its utility is clear.

### 19 November 2019
I have started the admin.php with functions to retrieve from the database the lists of bugs and users for use in the assignment and creation/editing tables. My goal for the admin tool is that it be a tab separated single sheet, so people can click on the tab and have it display content already generated within. Both this idea and the style sheet I am using for this are heavily based on the project I did in CS405, which also was in PHP.

### 1 November 2019
It is becoming apparent that the way I am used to thinking about databases based on both CS405 and my work experience has resulted in needing to explain the database logic to the team and make changes to ensure that everyone can store the information they need within the server. To this end I have been making changes to the database when requested, so the buildDatabase function can then create the appropriate tables regardless of who is running it and when.

### 31 October 2019
I updated the buildDatabase.php to be a class, and made the requested changes to the authentication database for Eric. I tested that in my local environment by wiping my entire database and rebuilding it via the index.php file. There was a lot of back and forth before I was able to get everything put together within the class, so it would function as expected in the index file. Debugging php is still not my most favorite programming thing ever, but I am getting better at reading the error messages.

### 7 October 2019
I created a PHP script to programmatically build the different database tables. There are currently 9 tables, which include six tables to handle storefront operations (product, category, size, color, customer, authentication and orders). The remaining tables are for bug creation and administration. The next steps are to populate the database tables, build the login and registration pages, and then modify the initial index file to include these new updates. Once the initial website functionality is completed, we will move onto the creation of bugs and the building of the bug assignment framework.

### 14 September 2019
Our initial meeting with the customer was on Friday, September 13, 2019. It is pretty clear that one of the biggest challenges for this project is that the scope is relatively large. The first step is to build a database driven website that incorporates at least the basics of web store technology. While everyone on the team has built websites and some of us have taken the web programming course, most of us have not built something with this scope and level of complexity.