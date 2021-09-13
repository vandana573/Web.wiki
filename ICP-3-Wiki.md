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
HTML:
Create a page that looks like the below mockup.
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip11.PNG)
Downloaded the source code from given zip file.
Included bootstrap files and bootstrap links in html file for adding responsiveness to the webpage.
Added "Rambla" font to make the webpage look similar as shown in the mockup.
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip12.PNG)
Inserted images as shown in the mockup with given width & height and also used "center-block" class to adjust the image to middle of the page.
Added links to the projects to my ICP folders which will take to my github.
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip13.PNG)

CSS:
Inserted basic css as most of them are already covered in bootstrap files.
Just added with & height for different images and font-family.
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip14.PNG)
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip15.PNG)

Output:
Final output and different snips with different sizes of the screen to show its responsiveness.
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip16.PNG)
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip17.PNG)
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip18.PNG)
![](https://github.com/vandana573/Web/blob/main/ICP-3/RPS%20game/Wiki%20Images/Snip19.PNG)

Video link: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=ead2f833-ce24-4586-b628-ada101837ed3