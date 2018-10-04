## TASK 1: Design Tic Tac Toe game using Angularjs.
## TASK 2: Design Youtube search using Angularjs.

### Name: Hima Bindu Vatsavayi
### Class ID: 28

### Partner name: A. Apoorva Geetanjali
### Class ID: 1

### APPORACH :

### TASK 1:
To design Tic Tac Toe we need 2 players. We created two human players.If any of the player wins then Winner is displayed and if both of them don't win then Draw is displayed. Reset button is used to reset the match.

### TASK 2:
To design the youtube search, we created a textbox(to enter the keyword to search) and button. When the user enters the keyword we are validating the keyword whether it is empty or not. If the keyword is empty then we are throwing an error else we are making API call to youtube and getting the result.

### DEMO:
https://www.youtube.com/watch?v=N3qKfar1hP4&feature=youtu.be

### SOURCE CODE FOR TICTACTOE GAME:
###OUTPUT
When one of the player wins, the output is displayed as per which player is won.
https://github.com/Apoorvag2597/labAssignment2
![](https://github.com/Apoorvag2597/labAssignment2/blob/master/IMAGES/WIN.PNG)

When it is draw match, the output is displayed as follows.
![](https://github.com/Apoorvag2597/labAssignment2/blob/master/IMAGES/draw.PNG)

First, the variables are declared for both the player i.r player 1 and player 2
![](https://github.com/Apoorvag2597/labAssignment2/blob/master/IMAGES/code1.PNG)

Here, the required winning combinations are declared from which the output is obtained. 
Onclick function is written for the user to click on the grid table. Also, to count everytime the player clicks player1num is taken.
![](https://github.com/Apoorvag2597/labAssignment2/blob/master/IMAGES/code2.PNG)

If any of the player count is 3, it checks the obtained count with the winning combinations. If they match, the winner id declared. Orelse, the user can play until he wins or the match is drawn.
![](https://github.com/Apoorvag2597/labAssignment2/blob/master/IMAGES/code3.PNG)  

Reset function is written so that user can start the game again after he finishing a game.
![](https://github.com/Apoorvag2597/labAssignment2/blob/master/IMAGES/code4.PNG)

### SOURCE CODE FOR YOUTUBE API:
###OUTPUT
![](https://github.com/Apoorvag2597/labAssignment2/blob/master/IMAGES/video_search1.PNG)

![](https://github.com/Apoorvag2597/labAssignment2/blob/master/IMAGES/video_search2.PNG)
The output is displayed as per the given keywords

https://github.com/Apoorvag2597/labAssignment2/blob/master/IMAGES/video_search3.PNG
When invalid text in entered in the search bar no result is displayed.


###SOURCE CODE

![](https://github.com/Apoorvag2597/labAssignment2/blob/master/IMAGES/vscode1.PNG)
First, On Click function is written for the search button.

![](https://github.com/Apoorvag2597/labAssignment2/blob/master/IMAGES/vscode2.PNG)
By using GET method, we are calling the API function. we are giving the URL, data set, and the maximum number of videos to be displayed when a keyword is entered. After this, they are also sorted the year by which they are uploaded. 
