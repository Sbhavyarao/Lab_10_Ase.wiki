# Objective: 
Deploy an application to Heroku.

# Prerequisites:
1. WebStorm IDE
2. Node
3. Expressjs
4. Angular
5. Install Heroku CLI 

# Implementation and Design:

1. Created an account in Heroku and also created an app bhavya-ase-lab10.


    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/1.PNG)



2.  Using Heroku login command we logged in to Heroku.


    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/2.1.PNG)



    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/2.2.PNG)



3.  We created a Procfile and in pacakage.json added node and npm versions.


    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/3.1.PNG)


    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/3.2.PNG)



4.  Added process.env.PORT || 3000 in index.js file.



    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/4.PNG)



5.   Committed the code to git and also pushed it to Heroku using the commands below.


* git add . 
* git commit -am "Lab10"
* git push heroku master



    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/5.PNG)


6.   Successfully deployed the application to Heroku.
*  https://bhavya-ase-lab10.herokuapp.com/



    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/6.PNG)



# Sample Output:

1. Login page will be shown at first.


    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/8.PNG)



2.  Added validations.


    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/9.PNG)



3.  Sign in tab will be opened after registration.


    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/10.PNG)


4.  After sign in an alert message will be displayed. User details which are stored in cookie will be displayed.



    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/11.PNG)



    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/12.PNG)



    ![](https://github.com/Sbhavyarao/Lab_10_Ase/blob/master/screenshots/13.PNG)


# Conclusion: 
* Learned how to deploy an application to Heroku.
  https://bhavya-ase-lab10.herokuapp.com 




















