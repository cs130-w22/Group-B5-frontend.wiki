Navigate to https://leetracer.herokuapp.com/ or start the app locally to access Leetracer.

<img width="1343" alt="Screen Shot 2022-02-28 at 6 56 15 PM" src="https://user-images.githubusercontent.com/33606565/156096423-24b494e3-1e75-4d2f-be51-eea6d8ad0e7d.png">

When initially accessing the website, you should click on one of two links to go to signup. You must have an account to participate in the features of the website, and clicking on 'Compete' in the navbar will redirect the user to the login page.

<img width="1433" alt="Screen Shot 2022-02-28 at 7 01 48 PM" src="https://user-images.githubusercontent.com/33606565/156096761-c6e27287-4a9e-4e6a-ad03-7e9fe15bdd20.png">

At the signup page, enter a username and password for your account. Be sure to write down your password, as there is no password reset mechanism available. Alternatively, if you already have an account, click on "Login" to reach the login page, and then enter your credentials to login to the website.

<img width="595" alt="Screen Shot 2022-02-28 at 7 05 28 PM" src="https://user-images.githubusercontent.com/33606565/156097160-1d175d05-ff08-47b7-b78b-9b9fae829bd6.png">

Attempting to use an existing username will result in an error like shown. Additionally, entering incorrect login information in the login page will give a similar error.

<img width="1436" alt="Screen Shot 2022-02-28 at 7 06 34 PM" src="https://user-images.githubusercontent.com/33606565/156097263-c4fa89cc-cc9b-424c-b86c-288e592117f9.png">

Logging in or signing up successfully brings the user to the matchmaking page, where the user can select the parameters for their race. The default options for a race are 'random' and 'easy', but they should be changed according to the user's preference. When you have selected your preferences, click 'start' to begin matchmaking. Alternatively, if you have a friend that has already created a private lobby, input their lobby code under "Join Lobby" and click the button.

<img width="1435" alt="Screen Shot 2022-02-28 at 7 54 28 PM" src="https://user-images.githubusercontent.com/33606565/156101785-221b0c26-f69b-4b4e-98fe-488aaa3d3efb.png">
Creating a private lobby will bring the user to a waiting room for that lobby. The lobby code can be distributed to friends to allow them to join the lobby. When everyone is ready, one person in the room should click on the start button, initiating the race. 

 
<img width="1433" alt="Screen Shot 2022-02-28 at 8 16 40 PM" src="https://user-images.githubusercontent.com/33606565/156103907-bc7462c7-2fd9-463e-9ddd-a4f7f41bdd42.png">
Alternatively, if the selected matchmaking mode is 'private', then one of two things can happen. If the server cannot find an opponent who is also searching and selected a the same difficulty, then the user will be in the waiting screen until they are matched. They can stop this searching by clicking the 'stop searching' button. If the server can immediately match them with an opponent, the user will go immediately to the race window. 

<img width="1428" alt="Screen Shot 2022-03-05 at 4 44 33 PM" src="https://user-images.githubusercontent.com/33606565/156904583-0cdd3479-ff44-4875-a52b-d9793ea0ef8c.png">
Once the race has started, you will have the question given to you and a space to write your answer in the provided starter code. Press the 'submit' button to submit your code and get a response. If the code does not pass all test cases, you will be told how many testcases you passed and the last testcase that you failed in the submission. When any player in the race submits their code, a notification on their success is sent to everyone in the race. 

<img width="1428" alt="Screen Shot 2022-03-05 at 4 36 27 PM" src="https://user-images.githubusercontent.com/33606565/156904589-1cedb28c-f6a0-41ba-ab1f-0d023dbb80c2.png">
When a player submits code that passes all testcases, all users' races end, and a window appears notifying them of the winner. You can then exit back to the matchmaking page to play again. 
