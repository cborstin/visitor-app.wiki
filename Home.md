Welcome to the visitor-app wiki!

## Overview
![](https://github.com/cborstin/visitor-app/blob/master/Screenshot.png)


This app supports the following features:

-Allows user to see all visitors on table, 10 per page. Has scrollbar on bottom of the page. <br/>
-Allows user to create a new visitor by selecting <br/>
-Allows user to filter all users by name by selecting enter on the searchbar <br/>
-Allows user to filter all signed in users by selecting the checkbox shown on Signed Out Column <br/>

## Tests
There are tests located: <br/>
-api/test_api.py (backend) <br/>
-src/VisitorUtil.test.ts (frontend)<br/>
<br/><br/>
Note<br/>:
Unfornuately, due to app setup, I could not get jest to work correctly render components in tests, so component tests are not included. If this was available, additional tests I would include are:<br/><br/>
-App component renders correctly <br/>
-Selecting add button triggers modal <br/>
-Selecting new user makes a call to appropriate VisitorUtil function <br/>
-Selecting checkbox makes a call to appropriate VisitorUtil function <br/>