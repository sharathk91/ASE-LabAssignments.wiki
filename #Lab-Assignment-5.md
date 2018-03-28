**Steps for creating Mean Stack Application with Client/Server, Login & Register Page, Mongo Database,CRUD Operations and a module**

**Creating MLab Account**

1. Create an Mlab account and verify the email address
2. Now create and register a new database name. I have created "aseproject" as my data base
3. Then create a collection and register the Database user by giving the username and password
4. Now enable the data api in Mlab account from the account profile using Enable data access API
5. Now we can get the URL from Mlab account to connect to the Mongo database from any third party applications.

**Login/Register and insert into Mongo DB**

6. Create an Ionic Application with blank template using Node JS terminal
7. Go to the path where the application is built
8. Created a login and register page with email and password as the inputs
9. Create a project in the Firebase and authenticate with the login and register page created in ionic

**Mongo Database**

10. Create a Node JS Server that will listen to the application running at localhost with port no 8080
11. Now in the angular js file where the login/register functionality is implemented, collect the register form details from the client and post it to the register page.
12. In the node js server file created earlier, receive the details posted from the angular JS and pass the data to the mongo database.
13. To insert the form details,create a mongo collection with database name and post the details
14. User can register with the email and password that will be stored in the firebase cloud and Mongo DB
15. In the Node JS server file, print the details in the console after inserting the details into Mongo DB 
16. After registering, the user can login with the email and password created and navigate to the Home Screen


