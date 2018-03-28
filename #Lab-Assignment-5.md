**Name: Sharath Koppu,Class ID- 13,Team 10-2 **

**Technical partner Details: Name: Aravind Sheri,Class ID- 36,Team 10-2**

**Contribution:**

**Sharath: Login/Register with Mongo Database and Web Service with CRUD Operation in Mongo DB  (50%)**

**Aravind: Node module (Google Geolocation) and UI (50%)**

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

**Calling Rest Service and updating the results(CRUD Operations) in Mongo Database**

17. In the Mongo DB, for each and every user registeration a document is created with Email and password
18. Clarifai Tweb service is used to visualize the images requested to API
19. User can upload an image from his phone/web
20. Once image is uploaded, we can see the image the user has uploaded onto the screen
21. We can get the prediction analysis of the image by requesting the base64 format of the image to the Clarifai Rest API
22. Once the request has made, the API returns top 20 results in the form of JSON
23. We are showing the top 10 results out of 20 that are being fetched
24. The top 10 results of the JSON data are now stored into the Mongo Database by updating the document created during register form

**Google Geolocation Node Module**

25. We used the Google Geolocation Cordova plugin to show the users current location
26. We are showing the latitude and longitude of the user where he is present
27. Along with the above we are also showing the users street address with the google map along with the marker on it
28. We used the google geolocation API to get the above details
29. To work in ionic we need to install cordova plugin for ionic
30. The prerequisite to work geolocation is we need to enable location services in the phone

**Screenshots**
![Node JS Server Start](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%205/Documentation/node%20server%20start.png)

![Login](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%205/Documentation/login.png)

![Register](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%205/Documentation/register_details.png)

![Mongo DB Insertion](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%205/Documentation/mongodb_insertion.png)

![Node JS Server insertion of MongoDB](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%205/Documentation/node%20server%20_insertion.png)

![Web services ](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%205/Documentation/home.png)

![Clarifai API](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%205/Documentation/update%20details.png)

![Output](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%205/Documentation/prediction.png)

![MongoDB Updation](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%205/Documentation/mongodb_updation.png)

![Node JS Server updation](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%205/Documentation/node%20server_updation.png)

![Geolocation node Module](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%205/Documentation/geolocation_module.png)