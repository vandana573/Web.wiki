ICP 8

ICP Group 42

Name: Vandana Maddi

Email: vmndk@umsystem.edu

Partner Name: Priyanka Kunala

Partner email: pspdm6@umsystem.edu

Partner Repository: https://github.com/UMKC-APL-WebMobileProgramming/ICP8-priyanka0697

ICP Report: https://github.com/vandana573/Web/wiki/ICP-8-Wiki

ICP Video: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=1d91fcb7-4bd7-4e3f-80b6-adcc005e7456

GitHub (Sourcecode): https://github.com/UMKC-APL-WebMobileProgramming/ICP8-vandana573/tree/main/ICP-8

# Simple Login: 

Create a basic login application 

Understand the starter code given for text view, button view, and make a simple login application with the following requirements. 

a.The main activity should look as below (make suitable changes for the login app!). 

b.Create the 'Login' button on the login screen

c.When clicked on the 'Login' button, the screen should navigate to the welcome screen if the login credentials are valid. Otherwise, the app should display an appropriate message to the user

d.Create the 'LOGOUT' button on the welcome screen

e.When clicked on the 'LOGOUT' button, the screen should navigate to the login screen 

# Software required:

Android

JDK

Login Code:

Calling login() function where it checks-

If Username & Password are not empty. If not empty then checks username=Vandana & password=Maddi and redirects to Home page(MainActivity.XML)

![](https://github.com/vandana573/Web/blob/main/ICP-8/Snips/Snip1.PNG)

MainActivity.XML

I have dragged 2 plain text components and 1 button

![](https://github.com/vandana573/Web/blob/main/ICP-8/Snips/Snip2.PNG)

ViewActivity.XML

Here, I have dragged a text box and a button and named it as logout.

![](https://github.com/vandana573/Web/blob/main/ICP-8/Snips/Snip3.PNG)

Logout Code:

After clicking Logout button, Calls logout code and redirects to homepage

![](https://github.com/vandana573/Web/blob/main/ICP-8/Snips/Snip4.PNG)

Outputs:

Login Screen:

Below is the login screen for entering credentials.

![](https://github.com/vandana573/Web/blob/main/ICP-8/Snips/Snip5.PNG)

Here, I have entered values for username & Password which i have hard coded in MainActivity.java

![](https://github.com/vandana573/Web/blob/main/ICP-8/Snips/Snip7.PNG)

Home Page:

After giving correct crendentials, it will redirect you to below HomePage.

![](https://github.com/vandana573/Web/blob/main/ICP-8/Snips/Snip6.PNG)

After clicking Logout button, it will take you to HomePage.


Invalid Credentials:

If given credentials doesn't match with the values in the code, it gives a popup saying Incorrect Credentials.

![](https://github.com/vandana573/Web/blob/main/ICP-8/Snips/Snip8.PNG)
