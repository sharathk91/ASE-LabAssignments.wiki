**Steps for creating Mean Stack Application with Client/Server, Login & Register Page, Mongo Database,CRUD Operations and a module**

1. Create an Ionic Application with blank template using Node JS terminal
2. Go to the path where the application is built
3. Created a login and register page with email and password as the inputs
4. Create a project in the Firebase and authenticate with the login and register page created in ionic
5. User can register with the email and password that will be stored in the firebase cloud
6. After registering, the user can login with the email and password created and navigate to the Home Screen

**Creating MLab Account**

Create an Mlab account and verify the email address
Now create and register a new database name. I have created "aseproject" as my data base
Then create a collection and register the Database user by giving the username and password
Now enable the data api in Mlab account from the account profile using Enable data access API
Now we can get the URL from Mlab account to connect to the Mongo database from any third party applications.

**Inserting Data into Mongo DB**

Create a JS file for inserting the data into Mongo DB in the Node JS application
Create a mongo client to connect the mongo db using the url created
Define all the parameters to insert the data into the Mongo Database like class id, first name,last name, phone no, email, address,city,state.
Using the database collection and database name insert each data into Mongo DB
Now print the data inserted into the console if the insertion is success
