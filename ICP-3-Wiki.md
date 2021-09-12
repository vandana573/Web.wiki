Web_ICP3

Task1:
Build the game of rock paper scissors using JavaScript.

HTML File:
HTML gives the basic structure of the game. styles.css file is linked in the head tag which will be used for styling the HTML. script.js is linked at the bottom of the page to prevent any errors while loading the page and it will also increase the website response time.
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip1.png)
A header tag is used to display the title on the screen.
A div contains three buttons rock, paper, and scissors which the user can use to give the input.
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip2.PNG)

CSS Styles:
This styling is used for the background colors & buttons arrangements in the game.
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip3.PNG)

Scripting:
Created 3 variables called rock_div, paper_div, scissors_div to know the clicked button id's which are linked in html.
Computer choice is done by using Math.random() function where we multiplied the result with 3 so that 0 is for rock, 1 is for paper and 2 is for scissors.
created an array name choices to store values[r,p,s] and returned respective value(randomNumber returned value * 3] using return choices[randomNumber].
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip4.PNG)

User choice is done by using switch statements where I wrote different possibilities for winning the user, losing the user and when both user & computer hits the same(tie).
Finally it calls the respective function called win(), lose(), tie() based on the cases in switch statement and gives the alert popup.
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip5.PNG)
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip6.PNG)

Output:
Here is the output for the game and different cases of winning, losing and when it's drawed.

![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip7.PNG)
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip8.PNG)
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip9.PNG)
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip10.PNG)


Task2:
