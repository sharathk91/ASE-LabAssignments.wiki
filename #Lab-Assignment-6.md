**Name: Sharath Koppu,Class ID- 13,Team 10-2**

**Technical partner Details: Name: Aravind Sheri,Class ID- 36,Team 10-2**

**Contribution:**

**Sharath: Pushing the Project into Git and Heroku Cloud, Wiki document (50%)**

**Aravind: Configuration files required for Cloud deployment, Turntin document (50%)**

**Steps for Deploying the Application into Cloud Platform - Heroku**

Heroku Cloud Deployment Link : [Heroku Deployment](https://thawing-tundra-14789.herokuapp.com/)

Credentials: sharathk91@gmail.com/sharath@vce

**Configurations**

1. Register into Heroku and create an account
2. Download the Heroku CLI for windows
3. Go to Nodejs terminal and install Heroku CLI
4. Check whether Heroku is installed using heroku -version

**Web service Application**

5. Created a web service using Clarifai API for prediction of image
6. For this create a html page to take the input as the image from user
7. Pass the uploaded image base 64 value to the API using HTTP post method in the Angular JS code
8. Now show the results to the user

**Steps for Deploying application into cloud**

9. Add the server js file created into the Package JSON file as a starting script
10. Add the express dependencies into the Package JSON file
11. Now install the dependencies of express using npm install express --save
12. Specify the server file as the starting point of the application in Profile page
13. Now go to terminal where the Nodejs application is located and login to Heroku using heroku login
14. Specify the Email and Password created in the terminal
15. Now check whether the application is running in the localhost using heroku local web
16. Now Initailaize the github project
17. Then add to the github repository
18. Now commit the changes to the uploaded github repository
19. Now create the Heroku URL where the application is deployed using heroku create
20. Now push the application to the Heroku cloud using the URL created earlier by using the command git push --set-upstream <<URL created in Step 19>> master
21. Now we can check the application deployment in the heroku by logging into it using the credentials registered.
22. we can run the application from the heroku by opening the application from the heroku cloud

**Screenshots**

![cloud deployment](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%206/Documentation/project%20deployment.png)

![App in heroku](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%206/Documentation/app%20in%20heroku%20cloud.png)

![Cloud Link](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%206/Documentation/cloud%20execution.png)

![Home](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%206/Documentation/home.png)

![Web service](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%206/Documentation/web%20service.png)

![OCR](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%206/Documentation/web%20service.png)

![OCR Screen](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/ocr%20screen.png)

![Choose image](https://github.com/sharathk91/CS5551_Team10_LabAssignments/blob/master/Lab%20Assignment%204/Documentation/choose%20photo.png)

![Add image](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/add%20image.png)

![Image Uploaded](https://github.com/sharathk91/CS5551_Team10_LabAssignments/blob/master/Lab%20Assignment%204/Documentation/Take%20photo.png)

![Word detection](https://github.com/sharathk91/CS5551_Team10_LabAssignments/blob/master/Lab%20Assignment%204/Documentation/OCR%20detection.png)

