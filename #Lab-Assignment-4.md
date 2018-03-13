**Name: Sharath Koppu,Class ID- 13,Team 10-2 Technical partner Details: Name: Aravind Sheri,Class ID- 36,Team 10-2**

**Contribution:**

Sharath: Webservice 1 (Clarifai API) , OCR Detection and UI (50%) Aravind: Login and Register, Webservice 2 (Cairos API) , Karma and Jasmine Test Cases  (50%)

**Lab Assignment #4: Creating Login/Register, Webservices,Cordova Plugin and Karma unit test cases using Ionic framework**
**Ionic Application**
1. Create an Ionic Application with blank template using Node JS terminal
2. Go to the path where the application is built
3. Created a login and register page with email and password as the inputs 
4. Create a project in the Firebase and authenticate with the login and register page created in ionic
5. User can register with the email and password that will be stored in the firebase cloud
6. After registering, the user can login with the email and password created and navigate to the Home Screen
7. We have implemented two web services in the application

**Web service 1 using Clarifai API**

8. This web service is used to visualize the images requested to API
9. User can upload an image from his phone/web 
10. Once image is uploaded, we can see the image the user has uploaded onto the screen
11. We can get the prediction analysis of the image by requesting the base64 format of the image to the Clarifai Rest API
12. Once the request has made, the API returns top 20 results in the form of JSON
13. We are showing the top 10 results out of 20 that are being fetched

**Web service 2 using Cairos API**

14. This web service is used to Detect the Faces of single or multiple images
15. User can upload an image from his phone/web 
16. Once image is uploaded, we can see the image the user has uploaded onto the screen
17. We can get the analysis of the faces by requesting the base64 format of the image to the Cairos Rest API
18. Once the request has made, the API returns top results like Age,gender,Ethnicity, etc...in the form of JSON
19. We are showing only the Age and gender from the results of JSON and showing on the screen

**Cordova OCR Plugin for Ionic**

20. From the home screen we can navigate to the next screen on clicking of button OCR plugin located at the top right corner
21. This plugin will extract the text from the images
22. This will be helpful when the user travels from one country to other place and he might not known about the native languages of the place
23. The user can take the pic from his mobile or upload an existing photo into the application
24. After uploading the user can select analyse text to get the text from the images
25. This text needs to be passed to translator API's that will convert to our desired language

**Karma and Jasmine Unit test cases**

26. We have written 3 unit test cases for the login page using karma and jasmine frameword
27. Navigate to the Ionic project and go to the node_modules folder
28. Install the karma and jasmine modules using npm
29. Now create karma.conf JS file using npm
30. Add the files of JS,ionic,ngcordova, javascript controllers and test cases into the karma config file
31. Now create three test cases in angular js file
32. We have created test cases for username and password to check if the username is empty, password is empty and both username , password is empty
33. Test cases are executed through the karma.conf.js file and results are executed in the console

**Performance Testing using yslow**

34. Installed the yslow extension for chrome browser and started the application
35. We can see the results, grades and statistics of the application from the Yslow.

**Application Deployment**

36. The application is deployed and tested on both Web application and Android application

**Screenshots**

![Login](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/login.png)

![Login with details](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/login_details.png)

![Home Page](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/Home.png)

![Visual detection](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/Visual%20detection.png)

![Face Detection](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/Face%20detection.png)

![OCR Home screen](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/ocr%20screen.png)

![Take image](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/add%20image.png)

![Image uploaded](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/image%20uploaded%20alert.png)

![Choose photo](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/choose%20photo.png)

![OCR Detection](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/OCR%20detection.png)

![Yslow grades](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/yslow_grade.png)

![yslow statistics](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/yslow_statistics.png)

![Test cases](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/testcases.png)

![Karma validation](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%204/Documentation/karma_1.png)