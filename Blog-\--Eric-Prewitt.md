# 11/30/19
Fixed bug relating to logging in without having verified your account, added reverify.php which is linked if the user tries to login without having done the email verification and allows resending email verification link, and added initial name cookie bug to login.php.
# 11/24/19
Initial styling for login, registration and first time account information pages.
# 11/16/19
Initial forgot password pages, bugfixes in login and firsttime.
# 11/14/19
Fixed initial customer table population error (yay typos), added a "retype password" prompt to registration and added an second "admin" redirection prototype.
# 11/13/19
Split account info creation into 2 pages, one only used if the user is somehow not logged in when he gets to the page.
# 11/10/19
Added a page (firsttime.php) for initial account information population upon user account verification.
# 10/31/19
Updated the registration and login pages to add email verification and password hashing. Created a verification page to interface with the verification emails. Added a readme for XAMPP settings needed for verification emails to be properly sent.
# 10/12/19
Created functional prototypes of login and registration pages, with basic user input validity checking and mySQL queries. Next, need to make password function more robust (hashing) and add email functionality for account validation and forgot password functionality.
# 10/9/19
Set up XAMPP enviroment on both developer environments I use to be able to test .php and database implementation.
# 10/8/19
Began working on basic login page for web store.