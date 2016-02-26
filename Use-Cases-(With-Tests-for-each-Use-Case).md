If you would like to download these cases, we have uploaded a docx file with all of the use cases here: 

https://github.com/401ChemistryGenealogy/ChemistryGenealogy/blob/master/doc/Use%20Cases.docx

Note: With regards to tests, there are going to be (1) acceptance tests and (2) unit tests. Unit tests will be denoted with a [u] immediately before the test. Unless there is a [u], the test is an acceptance test.

-----

### Registration and Login

|1||
|---|---|
|<b>Use Case Name</b>|Register for website|
|<b>Participating Actors</b>|Not Logged In User|
|<b>Goal</b>|Obtain a new personal account for this particular user.|
|<b>Trigger</b>|User chooses to register for a new account from the login page.|
|<b>Precondition</b>|User does not have an account and desires a new one.|
|<b>Postcondition</b>|User's information for a new account is sent to an administrator for approval.|
|<b>Basic Flow</b>|<ol><li>Website prompts for the user’s first and last name, their email, and a password.</li><li>User enters their information.</li><li>User submits information.</li><li>System creates a new user with the given information.</li><li>System sends the information to an administrator for approval.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;2. Email is already in use<br>&emsp;&emsp;2.1. System displays a notification to the user informing them that the email is already taken.<br>&emsp;&emsp;2.2. System returns to step 1.|
|<b>Tests</b>|<ol><li>Upon arriving at the login screen, confirm that the prompt is displayed.</li><li>Test that the user can input text in (1) first name field (2) last name field (3) email field (4) password field.</li><li>Test that the user can successfully submit their information to the System.</li><li>[u] Test that the database (1) makes a new user (2) that the new user has the information that the User submitted (3) that this account CAN be accessed with the email and password combination tied to it.</li><li>Test that the information is sent to an administrator's notifications</li></ol>|

|2||
|---|---|
|<b>Use Case Name</b>|Log into website|
|<b>Participating Actors</b>|Not Logged In User|
|<b>Goal</b>|Obtain logged in status on website with a registered account.|
|<b>Trigger</b>|User desires to be logged into the website.|
|<b>Precondition</b>|User is not logged into the website.|
|<b>Postcondition</b>|User is logged into the website.|
|<b>Basic Flow</b>|<ol><li>System prompts for email and password entry.</li><li>User supplies the email and password.</li><li>User confirms submission.</li><li>System logs in the User with the credentials provided.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;3. Incorrect email and password combination.<br>&emsp;&emsp;3.1. System displays a notification to the user stating that they entered incorrect email or password.<br>&emsp;&emsp;3.2. System returns to step 1.|
|<b>Tests</b>|<ol><li>Test that the System displays the prompt for email and password entry.</li><li>Test that the User can input their email and password.</li><li>Test that the User can submit their entered email and password combination to the System.</li><li>[u] Test that the System successfully logs in the user with the supplied credentials.</li></ol>|

|3||
|---|---|
|<b>Use Case Name</b>|Ability to Log Out|
|<b>Participating Actors</b>|Logged In Users|
|<b>Goal</b>|User is logged out of the System.|
|<b>Trigger</b>|User desires to log out of the System.|
|<b>Precondition</b>|User is logged into the System.|
|<b>Postcondition</b>|User is logged out of the System.|
|<b>Basic Flow</b>|<ol><li>User hits the log out button.</li><li>System logs the User out.</li><li>System returns User to the default entry page of the website.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;3. User is not connected to the internet.<br>&emsp;&emsp;3.1. System displays a notification that the User is not connected to the internet.<br>&emsp;&emsp;3.2. System returns to the original page where the user clicked the link (No change).|
|<b>Tests</b>|<ol><li>Test that Users are logged into the System.</li><li>Test that the System displays a method to the User to log out of the System.</li><li>Test that the method displayed to log out of the System is functional.</li><li>Test that the method, once pressed, will inform the server to log the User out of the system.</li><li>Test that the User is properly logged out (such as reloading the page won’t log them in).</li><li>Test that upon being logged out that the User is brought to the main entry page of the System.</li><li>Test that if the User is not connected to the internet that they are notified of it by the System.</li><li>Test that if the User is not connected to the internet that they remain on the same page.</li></ol>|

###General User Functions

|4||
|---|---| 
|<b>Use Case Name</b>|Visualization|
|<b>Participating Actors</b>|Users|
|<b>Goal</b>|Display a visual representation of the database data.|
|<b>Trigger</b>|User desires to see a visual representation of the website’s data.|
|<b>Precondition</b>|The user doesn’t see a visual representation of the data.|
|<b>Postcondition</b>|The user now sees a visual representation of the data.|
|<b>Basic Flow</b>|<ol><li>User clicks to the visualization page.</li><li>System displays the visualization page and all search options. </li><li>User has the information displayed for a particular node of the graph where visualizations like graph are represented by the node-vertex relationship, contributed relationships, etc. are presented on the page for the node the user is currently on.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;2. User is not connected to the internet.<br>&emsp;&emsp;2.1. System displays a notification that the User is not connected to the internet.<br>&emsp;&emsp;2.2. System returns to the original page where the user clicked the link (No change).|
|<b>Tests</b>|<ol><li>Test to see that there is an option to go to Visualize the data.</li><li>Test if the method can be interacted with by the User.</li><li>Test if the User is taken to the Visualization page.</li><li>Test if the Visualizations and search options are displayed.</li></ol>|

|5||
|---|---|
|<b>Use Case Name</b>|Search|
|<b>Participating Actors</b>|Users|
|<b>Goal</b>|To search for a particular person on the website and obtain the results.|
|<b>Trigger</b>|User wants to find someone through the search page.|
|<b>Precondition</b>|User does not see the person through the search.|
|<b>Postcondition</b>|User is presented with the data of the search.|
|<b>Basic Flow</b>|<ol><li>User navigates to the home page where the search option is in.</li><li>User selects the search field that they desire to search in.</li><li>User types in what they want to search for into the box and initiates the search.</li><li>The System takes in the supplied entry and then searches the database for related results.</li><li>The System presents the results from the query to the User.</li></ol>|
|<b>Exception</b>s|&nbsp;&nbsp;2. User selects wrong search field<br>&emsp;&emsp;2.1. The search will run as normally, but is very unlikely to return the desired results.<br>&emsp;&emsp;2.2. Do not flag the user, continue as if nothing was wrong.<br>&nbsp;&nbsp;4. The field desired to be searched for does not exist.<br>&emsp;&emsp;4.1. Proceed to the same final search page (step 5) however (refer to 4.2):<br>&emsp;&emsp;4.2. System displays a notification displaying to the User their search query had no results.|
|<b>Tests</b>|<ol><li>Test that the User has a method to navigate to the page.</li><li>Test that the User can select search fields.</li><li>Test that the User can type input data into the search tool.</li><li>[u] Test that the User can begin a search with the query they chose.</li><li>[u] Test that the System searches the database for the related results.</li><li>[u] Extensively test that the database returns accurate results to the User’s queries.</li><li>[u] Test that the System presents the accurate results to the User.</li><li>[u] Test that if the query has no results, the User is informed of it.</li><li>Test that incorrect field and query information can still work and proceeds as if normal.</li></ol>

|6||
|---|---|
|<b>Use Case Name</b>|Detail Information|
|<b>Participating Actors</b>|Users|
|<b>Goal</b>|To obtain information of a particular person.|
|<b>Trigger</b>|User desires to learn more about a particular person.|
|<b>Precondition</b>|User does not know information about the other person.|
|<b>Postcondition</b>|Information of the person is displayed to the User.|
|<b>Basic Flow</b>|<ol><li>User navigates through the search results and chooses to view more information about a person.</li><li>The System presents the User with the person's information.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;2. User is not connected to the internet.<br>&emsp;&emsp;2.1. System displays a notification that the User is not connected to the internet.<br>&emsp;&emsp;2.2. System returns to the original page where the user clicked the link (No change).|
|<b>Tests</b>|<ol><li>Test that there is a method for Users to select to view the information of a person.</li><li>Test that the method is something a User can successfully interact with. (Is it functional?)</li><li>Test that upon utilizing the method, that the User is successfully shown the information.</li><li>[u] Test that the User is viewing the correct information.</li><li>Test that if the User is not connected to the internet, that they are notified of it.</li><li>Test that if the User is not connected to the internet then they remain on the same page (No 404, etc.)</li></ol>|

### Information Handling

|7||
|---|---|
|<b>Use Case Name</b>|Submit Information|
|<b>Participating Actors</b>|Logged In User|
|<b>Goal</b>|User submits new information.|
|<b>Trigger</b>|User would like to submit information.|
|<b>Precondition</b>|User knows what information they would like to submit.|
|<b>Postcondition</b>|Submitted information is sent to an administrator for approval.|
|<b>Basic Flow</b>|<ol><li>User chooses the option to submit information.</li><li>System displays the page for submitting new information about a person.</li><li>User enters the new information.</li><li>User confirms the new information they would like to add.</li><li>System creates a new save object of the edited data and stores it for audits.</li><li>System sends the new information to an administrator for approval.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;4. User loses internet connection when attempting to confirm their submission.<br>&emsp;&emsp;4.1. System displays notification to the user stating that they have lost internet connection.<br>&emsp;&emsp;4.2. System will remain on the same page with the text stored in it until the user resubmits.<br>&emsp;&emsp;4.3. User may alternatively leave the page and then the System will discard their information.<br>&nbsp;&nbsp;5. No database storage space left.<br>&emsp;&emsp;5.1. System will notify administrator of the issue.<br>&emsp;&emsp;5.2. System will display notification of the error to the user, stating inability to make the submission.|
|<b>Tests</b>|<ol><li>Test that the submit button is present on the page.</li><li>Test that the submit button is functional.</li><li>Test that the page presents to the User the submit information page.</li><li>Test that the User can successfully confirm the way they wish to submit the page’s information.</li><li>Test that the User has a method to input the data.</li><li>[u] Test that the User has a method to confirm the information, and that this commits them.</li><li>[u] Test that when the User confirms their commit that the System accepts it.</li><li>[u] Test that the System creates a new save object of data.</li><li>[u] Test that the System successfully maintains this new save object of data in the database.</li><li>Test that the information is sent to an administrator’s notifications.</li></ol>|

|8||
|---|---|
|<b>Use Case Name</b>|Edit Information|
|<b>Participating Actors</b>|Logged In User|
|<b>Goal</b>|User chooses to edit information.|
|<b>Trigger</b>|User desires to edit information.|
|<b>Precondition</b>|User knows what information they would like to edit.|
|<b>Postcondition</b>|Information is changed in the system.|
|<b>Basic Flow</b>|<ol><li>User locates piece of data that they wish to modify on the page.</li><li>User clicks the edit button.</li><li>System displays methods to edit the data on the page.</li><li>User decides what edits that they wish to make to the page and types them in.</li><li>User confirms that they want these changes made to the page.</li><li>System creates a new save object of the edited data and stores it for audits.</li><li>System displays the newly edited information to the user.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;5. User loses internet connection when attempting to confirm their edits.<br>&emsp;&emsp;5.1. System displays notification to the user stating that they have lost internet connection.<br>&emsp;&emsp;5.2. System will remain on the same edit page with the text stored in it until the user resubmits<br>&emsp;&emsp;5.3. User may alternatively leave the page and then the System will discard their typed in edits.<br>&nbsp;&nbsp;6. No database storage space left.<br>&emsp;&emsp;6.1. System will notify administrator of the issue.<br>&emsp;&emsp;6.2. System will display notification of the error to the user, stating inability to make edit.<br>&emsp;&emsp;6.3. No edit will be done to the data on the page, as if nothing ever happened.|
|<b>Tests</b>|<ol><li>Test that data is present on the page, as is the edit button.</li><li>Test that the edit button is functional.</li><li>Test that the page presents to the User the ways to edit the data on the page.</li><li>Test that the User can successfully confirm the way they wish to edit the page’s information.</li><li>Test that the User has a method to input the data modifications.</li><li>[u] Test that the User has a method to confirm their modifications, and that this commits them.</li><li>[u] Test that when the User confirms their commit that the System accepts the modifications.</li><li>[u] Test that the System accepts the changes that the System creates a new save object of data.</li><li>[u] Test that the System successfully maintains this new save object of data in the database.</li></ol>|

|9||
|---|---|
|<b>Use Case Name</b>|View Audit Trail of Edits|
|<b>Participating Actors</b>|Administrator|
|<b>Goal</b>|Administrator can see the edits made to a person’s information.|
|<b>Trigger</b>|Administrator would like to view edits made to a person’s page.|
|<b>Precondition</b>|The person’s information exists in the system.|
|<b>Postcondition</b>|System displays a log of edits to the Administrator.|
|<b>Basic Flow</b>|<ol><li>Administrator navigates to the information of a particular person.</li><li>Administrator chooses to view the log of edits made to the information.</li><li>System displays the log of edits for the information.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;3. Administrator is not connected to the internet.<br>&emsp;&emsp;3.1. System displays a notification that the Administrator is not connected to the internet.<br>&emsp;&emsp;3.2. System returns to the original page where the Administrator clicked the link (No change).|
|<b>Tests</b>|<ol><li>Test that there is a method for Administrators to select to view the log of information about a person.</li><li>Test that the method is something the Administrator can successfully interact with.</li><li>Test that the Administrator is shown the correct information.</li><li>Test that if the Administrator is not connected to the internet, that they are notified of it.</li><li>Test that if the Administrator is not connected to the internet, then they remain on the same page (No 404, etc.)</li></ol>|

|10||
|---|---|
|<b>Use Case Name</b>|Notifications|
|<b>Participating Actors</b>|Administrator|
|<b>Goal</b>|Administrator views notifications for new user and data information.|
|<b>Trigger</b>|Administrator would like to view their notifications.|
|<b>Precondition</b>|A new user or data entry is submitted to the system.|
|<b>Postcondition</b>|The System displays the Administrator's new notifications.|
|<b>Basic Flow</b>|<ol><li>Administrator navigates to their notifications.</li><li>System displays the Administrator’s list of notifications that require approval.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;2. Administrator is not currently online (no internet access or otherwise).<br>&emsp;&emsp;2.1. System displays a notification that the Administrator is not connected to the internet.<br>&emsp;&emsp;2.2. System returns to the original page where the Administrator clicked the link (No change).<br>&emsp;&emsp;2.3. System saves messages in the administrator inbox to display when they come online.<br>&emsp;&emsp;2.4. Until administrator approval, all modifications made to the new data are not committed.|
|<b>Tests</b>|<ol><li>[u] Test that the System recognizes when a new user or data information is added.</li><li>[u] Test that when the new information is added, the System notifies all Administrators.</li><li>[u] Test that all Administrator accounts receive a notification from the System.</li><li>Test that the Administrators can view these messages.</li><li>[u] Test that when the Administrators aren’t online, that messages are still received.</li></ol>|

|11||
|---|---|
|<b>Use Case Name</b>|Information Verification|
|<b>Participating Actors</b>|Administrator|
|<b>Goal</b>|Administrator approves new information coming into the System.|
|<b>Trigger</b>|Administrator would like to approve or disapprove new information while checking their notifications.|
|<b>Precondition</b>|A new user or data entry is submitted to the system and the Administrators are notified.|
|<b>Postcondition</b>|The System is modified depending on the Administrator's decision.|
|<b>Basic Flow</b>|&nbsp;&nbsp;1. Administrator chooses the information they would like to approve or disapprove.<br>&nbsp;&nbsp;2. If the Administrator decides to approve the modification.<br>&emsp;&emsp;2.1. Administrator confirms the data modification.<br>&emsp;&emsp;2.2. The System makes the changes to the database and the webpage. If the change is a new user, then the user is notified that their account has been approved.<br>&nbsp;&nbsp;3. If the Administrator decides to disapprove the modification.<br>&emsp;&emsp;3.1. Administrator denies the data modification.<br>&emsp;&emsp;3.2. The System drops any possible modifications that could have been made to the System.|
|<b>Exceptions</b>|&nbsp;&nbsp;2. There is an issue with the database being too full or some other error in the commit.<br>&emsp;&emsp;2.1. The system displays a notification to the Administrator stating the database problem.<br>&emsp;&emsp;2.2. No changes are committed to the database.|
|<b>Tests</b>|<ol><li>Test that the Administrators have a functional method to confirm or deny changes.</li><li>[u] Test that the confirmation or denial of changes is committed by the System.</li><li>[u] Test that the modifications if denied are dropped completely by the System.</li><li>[u] Test that if the modifications are accepted the database of the System is properly changed.</li><li>Test that once a decision is made that the Administrators have the messages marked as read.</li><li>[u] Test that changes are NOT committed to the database without Administrator permission.</li></ol>|