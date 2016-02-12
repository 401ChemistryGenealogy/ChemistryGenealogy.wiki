If you would like to download these cases, we have uploaded a docx file with all of the Use Cases here: 

(Outdated, please refer to points below.) 
https://github.com/401ChemistryGenealogy/ChemistryGenealogy/blob/master/Use%20Cases.docx
(Outdated, please refer to points below.) 

Note: With regards to tests there are going to be (1) acceptance tests and (2) unit tests. Unit tests will be denoted with a [u] immediately proceeding the test. Unless there is a [u] the test is an acceptance test.


### Registration and Login

|1||
|---|---|
|<b>Use Case Name</b>|Log into website|
|<b>Participating Actors</b>|Not Logged In User|
|<b>Goal</b>|Obtain logged in status on website with a registered account.|
|<b>Trigger</b>|User desires to be logged into the website.|
|<b>Precondition</b>|User is not logged into the website.|
|<b>Postcondition</b>|User is logged into the website.|
|<b>Basic Flow</b>|<ol><li>Website prompts for username and password entry.</li><li>User enters their username and password.</li><li>User submits username and password.</li><li>System creates a new user with the given username and password.</li><li>User is logged into the website as the account they just registered.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;2. Username is already in use<br>&emsp;&emsp;2.1. System displays a notification to the user informing them that the username is already taken.<br>&emsp;&emsp;2.2. System returns to step 1.<br>&nbsp;&nbsp;3.Special Character Filtration (Such as various ASCII symbols)<br>&emsp;&emsp;3.1. System displays a notification to the user stating that special characters are not allowed.<br>&emsp;&emsp;3.2. System returns to step 1.<br>&nbsp;&nbsp;3. Explicative Filtration.<br>&emsp;&emsp;3.1. System displays a notification to the user stating that a explicative word is not allowed<br>&emsp;&emsp;3.2. System returns to step 1.|
|<b>Tests</b>|<ol><li>Upon arriving at the login screen, confirm that the prompt is displayed.</li><li>Test that the user can input text in (1) username field (2) password field.</li><li>Test that the user can successfully submit their username and password to the System.</li><li>[u] Test that the database (1) makes a new user (2) that the new user has the username/password combo that the User submitted (3) that this account CAN be accessed with the username/password combo tied to it.</li><li>Test that the User is automatically logged into their account after this process.</li></ol>|

|2||
|---|---|
|<b>Use Case Name</b>|Register for website|
|<b>Participating Actors</b>|Not Logged In User|
|<b>Goal</b>|Obtain a new personal account for this particular user.|
|<b>Trigger</b>|User wants to be able to log in and have an account on the website.|
|<b>Precondition</b>|User does not have an account and desires a new one.|
|<b>Postcondition</b>|User creates a brand new account with given credentials on the website.|
|<b>Basic Flow</b>|<ol><li>System Prompts for username and password entry.</li><li>User supplies the username and password.</li><li>User confirms submission.</li><li>System logs in the User with the credentials provided.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;3. Incorrect username / password combination.<br>&emsp;&emsp;3.1. System displays a notification to the user stating that they entered incorrect username/pass.<br>&emsp;&emsp;3.2. System returns to step 1.|
|<b>Tests</b>|<ol><li>Test that the System displays the prompt for username/password entry.</li><li>Test that the User can input their username and password.</li><li>Test that the User can submit their entered username and password combo to the System.</li><li>[u] Test that the System successfully logs in the user with the supplied credentials.</li></ol>|

|3||
|---|---|
|<b>Use Case Name</b>|Ability to Log Out|
|<b>Participating Actors</b>|Logged In Users|
|<b>Goal</b>|The User is to be logged out of the System.|
|<b>Trigger</b>|User desires to log out of the System.|
|<b>Precondition</b>|User is logged into the System.|
|<b>Postcondition</b>|User is logged out of the System.|
|<b>Basic Flow</b>|<ol><li>User is logged into the system.</li><li>User hits the log out button.</li><li>System logs the User out.</li><li>System returns User to the default entry page of the Website.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;3. User is not connected to the internet.<br>&emsp;&emsp;3.1. System displays a notification that the User is not connected to the internet.<br>&emsp;&emsp;3.2. System returns to the original page where the user clicked the link (No change).|
|<b>Tests</b>|<ol><li>Test that Users are logged into the System.</li><li>Test that the System displays a method to the User to log out of the System.</li><li>Test that the method displayed to log out of the System is functional.</li><li>Test that the method, once pressed, will inform the server to log the User out of the system.</li><li>Test that the User is properly logged out (such as reloading the page won’t log them in).</li><li>Test that upon being logged out that the User is brought to the main entry page of the System.</li><li>Test that if the User is not connected to the internet that they are notified of it by the System.</li><li>Test that if the User is not connected to the internet that they remain on the same page.</li></ol>|

###General User Functions

|4||
|---|---|
|<b>Use Case Name</b>|Look up Privacy Information|
|<b>Participating Actors</b>|Users|
|<b>Goal</b>|Discover privacy information about the website.|
|<b>Trigger</b>|User desires to know about privacy on the website.|
|<b>Precondition</b>|User does not know the privacy terms on this website.|
|<b>Postcondition</b>|User reads and is informed of the privacy measures on the website.|
|<b>Basic Flow</b>|<ol><li>User navigates to the part of the page regarding privacy information.</li><li>User clicks the button dealing with privacy information.</li><li>System takes the User to the Website Page regarding Privacy Information.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;2. User is not connected to the internet.<br>&emsp;&emsp;2.1. System displays a notification that the User is not connected to the internet.<br>&emsp;&emsp;2.2. System returns to the original page where the user clicked the link (No change).|
|<b>Tests</b>|Basic Flow Testing:<br>&nbsp;&nbsp;1. Test that the User actually has a method to navigate to the Privacy Info Page.<br>&nbsp;&nbsp;2. Test that the link to navigate to the Privacy Info Page actually successfully works.<br>&nbsp;&nbsp;3. Test that the assumption that the User arrives on the Privacy Info Page is accurate.<br>Exception Testing:<br>&nbsp;&nbsp;2.1. Test that when a User has no internet that a notification is displayed if they attempt to navigate.<br>&nbsp;&nbsp;2.2. Test that when they are notified (as above) that their page doesn’t just vanish or cause an error.|

|5||
|---|---|
|<b>Use Case Name</b>|Look up Terms of Use Information|
|<b>Participating Actors</b>|Users|
|<b>Goal</b>|Discover Terms of Use Information for the website|
|<b>Trigger</b>|User desires to know about the Terms of Use for this website.|
|<b>Precondition</b>|User does not know the Terms of Use of the website.|
|<b>Postcondition</b>|User reads and is informed of the Terms of Use of the website.|
|<b>Basic Flow</b>|<ol><li>User navigates to the part of the page regarding Terms of Use information.</li><li>User clicks the button dealing with Terms of Use information.</li><li>System takes the User to the Website Page regarding Terms of Use Information.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;2. User is not connected to the internet.<br>&emsp;&emsp;2.1. System displays a notification that the User is not connected to the internet.<br>&emsp;&emsp;2.2. System returns to the original page where the user clicked the link (No change).|
|<b>Tests</b>|Basic Flow Testing:<br>&nbsp;&nbsp;1. Test that the User actually has a method to navigate to the Privacy Info Page.<br>&nbsp;&nbsp;2. Test that the link to navigate to the Privacy Info Page actually successfully works.<br>&nbsp;&nbsp;3. Test that the assumption that the User arrives on the Privacy Info Page is accurate.<br>Exception Testing:<br>&nbsp;&nbsp;2.1. Test that when a User has no internet that a notification is displayed if they attempt to navigate.<br>&nbsp;&nbsp;2.2.Test that when they are notified (as above) that their page doesn’t just vanish or cause an error.|

|6||
|---|---|
|<b>Use Case Name</b>|View Contact Information|
|<b>Participating Actors</b>|Users|
|<b>Goal</b>|Obtain Contact Information.|
|<b>Trigger</b>|User desires to get contact information (for whatever reason).|
|<b>Precondition</b>|User doesn’t know the contact information.|
|<b>Postcondition</b>|User knows the contact information.|
|<b>Basic Flow</b>|<ol><li>User navigates to the part of the page regarding Contact Information.</li><li>User clicks the button dealing with Contact Information.System takes the User to the Website Page regarding Contact Information.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;2. User is not connected to the internet.<br>&emsp;&emsp;2.1. System displays a notification that the User is not connected to the internet.<br>&emsp;&emsp;2.2. System returns to the original page where the user clicked the link (No change).|
|<b>Tests</b>|<ol><li>Test to see if the user is given a method to navigate to the page of Contact Information.</li><li>Test that the method to navigate to the Contact Information page is functional.</li><li>Test to see, that upon click, that the User is successfully taken to Contact Information webpage.</li></ol>|

|7||
|---|---| 
|<b>Use Case Name</b>|Visualization|
|<b>Participating Actors</b>|Users|
|<b>Goal</b>|Display a visual representation of the database data.|
|<b>Trigger</b>|User desires to see a visual representation of the website’s data.|
|<b>Precondition</b>|The user doesn’t see a visual representation of the data.|
|<b>Postcondition</b>|The user now sees a visual representation of the data.|
|<b>Basic Flow</b>|<ol><li>User clicks to the visualization page.</li><li>System displays the visualization page and all search options. </li><li>User has the information displayed for a particular node of the graph where visualizations like graph are represented by the node-vertex relationship, contributed relationships, etc are presented on the page for the node the user is on currently.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;2. User is not connected to the internet.<br>&emsp;&emsp;2.1. System displays a notification that the User is not connected to the internet.<br>&emsp;&emsp;2.2. System returns to the original page where the user clicked the link (No change).|
|<b>Tests</b>|<ol><li>Test to see that there is an option to go to Visualize the data.</li><li>Test if the method can be interacted with by the User.</li><li>Test if the User is taken to the Visualization page.</li><li>Test if the Visualizations and search options are displayed.</li></ol>|

|8||
|---|---|
|<b>Use Case Name</b>|Search (Advanced Search)|
|<b>Participating Actors</b>|Users|
|<b>Goal</b>|To search for a particular field on the website and obtain results of said search.|
|<b>Trigger</b>|User wants to find someone/something/a research topic/etc.|
|<b>Precondition</b>|User not being able to see a particular set of data on a search.|
|<b>Postcondition</b>|User is presented with the data of the search.|
|<b>Basic Flow</b>|<ol><li>User clicks on the System button to navigate to the Search Page.</li><li>User selects the search field that they desire to search in.</li><li>The User types in what they want to search for into the box and initiates the search.</li><li>The System takes in the supplied entry and then searches the database for related results.</li><li>The System presents the results from the query to the User.</li></ol>|
|<b>Exception</b>s|&nbsp;&nbsp;2. User selects wrong search field<br>&emsp;&emsp;2.1. The search will run as normally, but is very unlikely to return the desired results.<br>&emsp;&emsp;2.2. Do not flag the user, continue as if nothing was wrong.<br>&nbsp;&nbsp;4. The field desired to be searched for does not exist.<br>&emsp;&emsp;4.1. Proceed to the same final search page (step 5) however (refer to 4.2):<br>&emsp;&emsp;4.2. System displays a notification displaying to the User their search query had no results.|
|<b>Tests</b>|<ol><li>Test that the User has a method to navigate to the page.</li><li>Test that the User can select search fields.</li><li>Test that the User can type input data into the search tool.</li><li>[u] Test that the User can begin a search with the query they chose.</li><li>[u] Test that the System searches the database for the related results.</li><li>[u] Extensively Test that the database returns accurate results to the User’s queries.</li><li>[u] Test that the System presents the accurate results to the User.</li><li>[u] Test that if the query has no results the User is informed of it.</li><li>Test that incorrect field and query information can still work and proceeds as if normal.</li></ol>

|9||
|---|---|
|<b>Use Case Name</b>|Profile Information|
|<b>Participating Actors</b>|Users|
|<b>Goal</b>|To obtain information of a particular user’s profile, and thus their info.|
|<b>Trigger</b>|User desires to learn more about a particular other User.|
|<b>Precondition</b>|User is unaware of the information of the other User.|
|<b>Postcondition</b>|User is now displayed the information of the other User.|
|<b>Basic Flow</b>|<ol><li>User navigates through the webpage and clicks on a particular User’s profile link.</li><li>The System presents the User with the Profile of the other User.</li><li>The User is now on the other User’s webpage.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;2. User is not connected to the internet.<br>&emsp;&emsp;2.1. System displays a notification that the User is not connected to the internet.<br>&emsp;&emsp;2.2. System returns to the original page where the user clicked the link (No change).|
|<b>Tests</b>|<ol><li>Test that there is a method for Users to select to view the Profile Information of another User.</li><li>Test that the method is something a User can successfully interact with. (Is it functional?)</li><li>Test that upon utilizing the method, that the User is successfully taken to the Profile Information.</li><li>[u] Test that the Profile the User is on is the correct Profile.</li><li>Test that if the User is not connected to the internet that they are notified of it.</li><li>Test that if the User is not connected to the internet they remain on the same page (No 404, etc)</li></ol>|

|10||
|---|---|
|<b>Use Case Name</b>|View a Specific Paper|
|<b>Participating Actors</b>|Users|
|<b>Goal</b>|User can view a specific Paper.|
|<b>Trigger</b>|User desires to view a specific Paper.|
|<b>Precondition</b>|User does not have a specific Paper of interest.|
|<b>Postcondition</b>|User now obtains the information on a specific Paper of interest.|
|<b>Basic Flow</b>|<ol><li>User navigates webpage and locates a specific Paper of interest.</li><li>User clicks the Paper of interest.</li><li>System provides the User with the Paper of interest. </li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;3. User is not connected to the internet.<br>&emsp;&emsp;3.1. System displays a notification that the User is not connected to the internet.<br>&emsp;&emsp;3.2. System returns to the original page where the user clicked the link (No change).|
|<b>Tests</b>|<ol><li>Test that the User has a method to navigate to the Paper of Interest.</li><li>Test that the method to examine the Paper is functional.</li><li>Test that upon interaction with the method, the User is taken to the Paper.</li><li>[u] Test that the Paper taken to is the proper paper.</li><li>[u] Test that the Paper was fully loaded with no errors.</li><li>Test if the User is not connected to the internet that they are notified of it.</li><li>Test that if the User is not connected to the internet that they are left on the same page.</li></ol>|

|11||
|---|---|
|<b>Use Case Name</b>|View a Specific Lab|
|<b>Participating Actors</b>|Users|
|<b>Goal</b>|User can view details of a specific Lab.|
|<b>Trigger</b>|User desires to view information on a specific Lab.|
|<b>Precondition</b>|User does not have information on a specific Lab.|
|<b>Postcondition</b>|User obtains information on a specific Lab.|
|<b>Basic Flow</b>|<ol><li>User navigates webpage to a specific lab of interest.</li><li>User clicks on a link to the lab of interest.</li><li>The System transfers the User to the page of the lab of interest.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;3. User is not connected to the internet.<br>&emsp;&emsp;3.1. System displays a notification that the User is not connected to the internet.<br>&emsp;&emsp;3.2. System returns to the original page where the user clicked the link (No change).|
|<b>Tests</b>|<ol><li>Test that the User has a method to view a specific Lab’s page.</li><li>Test that the method is functional.</li><li>Test that the User is successfully taken to the Lab’s page.</li><li>[u] Test that the Lab Page that the User arrives to is the correct Lab Page.</li><li>Test that if the User is not connected to the internet that they are notified of it.</li><li>Test that if the User is not connected to the Internet that they are left on the same page.</li></ol>|

### Information Handling

|12||
|---|---|
|<b>Use Case Name</b>|Edit Information|
|<b>Participating Actors</b>|Logged In User|
|<b>Goal</b>|User chooses to edit information.|
|<b>Trigger</b>|User desires to edit information.|
|<b>Precondition</b>|The user knows what information they would like to edit.|
|<b>Postcondition</b>|The information is edited on the website.|
|<b>Basic Flow</b>|<ol><li>User locates piece of data that they wish to modify on the page.</li><li>User clicks the edit button.</li><li>System displays methods to edit the data on the page.</li><li>User decides what edits that they wish to make to the page and types them in.</li><li>User confirms that they want these changes made to the page.</li><li>System creates a new save object of the edited data and stores it for later rollbacks.</li><li>System displays the new edited data to the User.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;5. User loses internet connection when attempting to confirm their edits.<br>&emsp;&emsp;5.1. System displays notification to the user stating that they have lost internet connection.<br>&emsp;&emsp;5.2. System will remain on the same edit page with the text stored in it until the user resubmits<br>&emsp;&emsp;5.3. User may alternatively leave the page and then the System will discard their typed in edits.<br>&nbsp;&nbsp;6. No database storage space left.<br>&emsp;&emsp;6.1. System will notify administrator of the issue.<br>&emsp;&emsp;6.2. System will display notification of the error to the user, stating inability to make edit.<br>&emsp;&emsp;6.3. No edit will be done to the data on the page, as if nothing ever happened.|
|<b>Tests</b>|<ol><li>Test that data is present on the page, as is the edit button.</li><li>Test that the edit button is functional.</li><li>Test that the page presents to the User the ways to edit the data on the page.</li><li>Test that the User can successfully confirm the way they wish to edit the page’s information.</li><li>Test that the User has a method to input the data modifications.</li><li>[u] Test that the User has a method to confirm their modifications, and that this commits them.</li><li>[u] Test that when the User confirms their commit that the System accepts the modifications.</li><li>[u] Test that the System accepts the changes that the System creates a new save object of data.</li><li>[u] Test that the System successfully maintains this new save object of data in the database.</li><li>[u] (Somewhat related.) Test that the data can be rolled back to this new saved data.</li></ol>|

|13||
|---|---|
|<b>Use Case Name</b>|Import Information|
|<b>Participating Actors</b>|Logged In User|
|<b>Goal</b>|User chooses to import information.|
|<b>Trigger</b>|The user chooses to import information.|
|<b>Precondition</b>|The user knows what information they would like to import.|
|<b>Postcondition</b>|The information is imported onto the System.|
|<b>Basic Flow</b>|<ol><li>User navigates to page where they can import information.</li><li>User selects the import button.</li><li>System presents the way to import data through XML files.</li><li>User selects the XML data to import into the System.System imports the XML data into it’s own database.</li><li>System displays the imported database onto the webpage.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;3. System does not have the desired method to import the data.<br>&emsp;&emsp;3.1. The option to select the method is grayed out.<br>&nbsp;&nbsp;4. There is no internet connection.<br>&emsp;&emsp;4.1. System displays a notification to the User where they have no internet connection.<br>&emsp;&emsp;4.2. Nothing is imported.<br>&nbsp;&nbsp;4. Desired data to import does not exist, is corrupted or otherwise cannot be done.<br>&emsp;&emsp;4.1. System displays a notification to the User stating that there is an error.<br>&nbsp;&nbsp;5. Database is full.<br>&emsp;&emsp;5.1. System displays a notification to the user that the database is full.<br>&emsp;&emsp;5.2. System displays a notification to the administrators of the database being full.|
|<b>Tests</b>|<ol><li>Test that the System displays the page where you can import information.</li><li>Test that there is a method to select to import information.</li><li>Test that the system, when requested, presents the various ways to import information.</li><li>Test that the user can select a way to import data successfully.</li><li>[u] Test that the System can successfully intake the data into itself.</li><li[u] >Test that the System has the data correctly maintained in it’s database.</li><li>[u] Test that the System displays to the User the imported data.</li><li>Test that if a method(s) are not available to import in some instances that they are greyed out.</li><li>Test that the System displays a notification to the User that states a lack of internet connection.</li><li>Test that if there is nothing to import that the System notifies the User of such.</li><li>[u] Test that if the database is full that the System will display an unspecific general error to the user.</li><li>[u] Test that if the database is full that the administrator will be notified of the issue.</li></ol>|

|14||
|---|---|
|<b>Use Case Name</b>|Ability to Reverse Edits|
|<b>Participating Actors</b>|Logged In User|
|<b>Goal</b>|User reverts information to an older version of an edit.|
|<b>Trigger</b>|User desires to revert the information on a page to a previous version.|
|<b>Precondition</b>|The user knows what information they would like to revert back to.|
|<b>Postcondition</b>|The information is edited on the website.|
|<b>Basic Flow</b>|<ol><li>User locates part of information they wish to edit.</li><li>User clicks the modify information button on the page.</li><li>System provides a new page that allow the modification of the information on the current page.</li><li>User selects option to roll back to a prior edit.</li><li>System commits the desired changes to the data.</li><li>User views newly updated data on the System.</li></ol>|
|<b>Exceptions</b>|&nbsp;&nbsp;2. User has no internet or has connectivity issues.<br>&emsp;&emsp;2.1. System displays notification that the User is experiencing connectivity issues.<br>&emsp;&emsp;2.2. System does not display the next page and instead stays on the current page.<br>&nbsp;&nbsp;4. User has no internet or has connectivity issues.<br>&emsp;&emsp;4.1. System displays notification that the User is experiencing connectivity issues.<br>&emsp;&emsp;4.2. System does not display the next page and instead stays on the current page.|
|<b>Tests</b>|<ol><li>Test that the User can view the current information.</li><li>Test that there is a method that the User can interact with to modify data.</li><li>Test that the method to modify data is functional.</li><li>Test that the System displays to the user a specialized page to modify information.</li><li>[u] Test that on this new specialized edit page that there is an option to rollback to a prior edit.</li><li>Test that the method to choose a prior edit is functional to logged in users.</li><li>[u] Test that once the User selects a prior edit that the System will commit the chosen change.</li><li>[u] Test that the database has successfully stored the changes to the data.</li><li>[u] Test that the User is now able to view the changes to the data.</li><li>Test that if the User has no internet connection that the System displays a notification to User.</li><li>Test that if the User has no internet connection that the System will stay on the current page.</li><li>[u] Test that if the User has no internet connection and is trying to submit a change that no change is made to the database. And follow test 10 and 11 for this case as well.</li></ol>|

|15||
|---|---|
|<b>Use Case Name</b>|Information Verification|
|<b>Participating Actors</b>|Administrator(s)|
|<b>Goal</b>|Administrators screen information coming into the System.|
|<b>Trigger</b>|Any edit, import or any other modification to the System.|
|<b>Precondition</b>|The system is unmodified and Administrator(s) are NOT notified.|
|<b>Postcondition</b>|The system is modified and the Administrator(s) ARE notified.|
|<b>Basic Flow</b>|&nbsp;&nbsp;1. Any user of the System provides some sort of data modification.<br>&nbsp;&nbsp;2. System notifies the/all Administrator(s) of this modification.<br>&nbsp;&nbsp;3. Administrator(s) may view their Administrator page to confirm or deny the data modifications.<br>&nbsp;&nbsp;4. If the Administrator decides to keep the data modification.<br>&emsp;&emsp;4.1. Administrator confirms the data modification.<br>&emsp;&emsp;4.2. The System makes the changes to the database and then the webpage.<br>&nbsp;&nbsp;5. If the Administrator(s) decide to not keep the data modification.<br>&emsp;&emsp;5.1. Administrator denies the data modification.<br>&emsp;&emsp;5.2. The System drops any possible modifications that could have been made to the System.|
|<b>Exceptions</b>|&nbsp;&nbsp;2. Administrator is not currently online (no internet access or otherwise).<br>&emsp;&emsp;2.1. Save messages in the administrator inbox to display when they come online.<br>&emsp;&emsp;2.2. Until administrator approval all modifications made to the data are not committed.<br>&nbsp;&nbsp;4. There is an issue with the database being too full or some other error in the commit.<br>&emsp;&emsp;4.1. The system displays a notification to the Administrator stating the database problem.<br>&emsp;&emsp;4.2. No changes are committed to the database.|
|<b>Tests</b>|<ol><li>[u] (Beforehand in other Use cases) Test that User modifications are stored by the System.</li><li>[u] Test that the System recognizes a modification to itself.</li><li>[u] Test that when the System notes a change to itself it sends a message to all Administrators.</li><li>[u] Test that all Administrator accounts receive a notification from the System.</li><li>Test that the Administrators can view these messages.</li><li>Test that the Administrators have a functional method to confirm or deny changes.</li><li>[u] Test that the confirm or denial of changes is committed by the System.</li><li>[u] Test that the modifications if denied are dropped completely by the System.</li><li>[u] Test that if the modifications are accepted the database of the System is properly changed.</li><li>Test that once a decision is made that the Administrators have the messages marked as read.</li><li>[u] Test that when the Administrators aren’t online that messages are still received.</li><li>[u] Test that changes are NOT committed to the database without Administrator permission.</li></ol>|