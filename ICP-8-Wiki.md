ICP 8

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

If Username & Password are not empty. If not empty then checks username=vandana & password=maddi and redirects to Home page

Logout Code:

After clicking Logout button, Calls logout code and redirects to homepage

Invalid Credentials:

If given credentials doesn't match with the values in the code, it gives a popup saying Invalid Username or Password.

Empty values:

If given no inputs for username and password, It says Username and Password shouldn't be empty.

Added internet permission in the AndroidManifest.xml file to enable internet access in the device/emulator 
