Name: Sharath Koppu,Class ID- 13,Team 10-2 Technical partner Details: Name: Aravind Sheri,Class ID- 36,Team 10-2

**Contribution: **

Sharath: Firebase Login & Registeration ,Firebase Realtime Storage Retreiving and Styling (50%) 
Aravind: Twitter Authentication , Media Futures and Watson API (50%)

#Lab Assignment 3: Android Application with Login/Register, Media Futures and API's
1. Create a new Application in Android
2. Create an Home Activity that shows the screen with Login/Register button and Login with Twitter Button
3. We need to create an xml for the home page and drag and drop two buttons with styling

**Configurations and API's**

4. we have used Firebase API to Register the user account in the application. For this we have created a project in Firebase and generated the Keys with SHA1 Authentication. Also we need to mention the android application package name. (Feature 1)
5. Fire base will then give JSON file to download and we need to import that into local android project source folder
6. We need to include the Firebase dependencies into the android application
7. When the user is Registered with his Email and password , a verification email will be sent to his email id
8. Once the user is verified, he can login to the application with the registered EmailID & Password
9. User can also login to application using Twitter Authentication (Feature 2)
10. For Twitter Authentication, we took the dependencies and API's from Firebase. We need to create an application in Twitter to get OAUTH Consumer Key, Shared Secret Key, Access Token & Access Secret. This Credentials are required to authenticate android application with Twitter login.
11. The above mentioned Keys are reuired to connect to API and need to include in our Application.

**In Android Application**

12. Created another two Activities and xml for the Firebase login home screen and Twitter login home screen
13. we are using Firebase real time storage to get the details persisted in Firebase and showing in the application
14. We are showing the team details with id in the home screen after logging in using firebase realtime storage (Feature 3)
15. We are using Media Gallery of android to upload an image from Phone and show it in the application (Feature 4)
16. We have used Watson machine learning API to show the language translation  (Feature 5)
17. After logout, the screen will redirect to login page
18. There is also a validation in the Email and password text labels. When the user logs in with out emailed/password then login will not happen instead it will throw validation fields.


**Screenshots**
![Home Screen](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/Home.png)

![Email Login Home Page](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/Email%20login%20home.png)

![Twitter Login Home Page](https://github.com/sharathk91/CS5551_Team10_LabAssignments/blob/master/Lab%20Assignment%203/Documentation/Twitter%20home.png)

![Validation Errors](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/validation.png)

![Account Registeration](https://github.com/sharathk91/CS5551_Team10_LabAssignments/blob/master/Lab%20Assignment%203/Documentation/login%20using%20email%20%26%20pwd.png)

![Verify Email](https://github.com/sharathk91/CS5551_Team10_LabAssignments/blob/master/Lab%20Assignment%203/Documentation/verify%20email.png)

![Email verification Link](https://github.com/sharathk91/CS5551_Team10_LabAssignments/blob/master/Lab%20Assignment%203/Documentation/email%20verify%20link.png)

![Email Verified Successfully](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/email%20verified.png)

![After Email Verification](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/after%20email%20verification.png)

![Firebase storage](https://github.com/sharathk91/CS5551_Team10_LabAssignments/blob/master/Lab%20Assignment%203/Documentation/firebase%20storage.png)

![Firebase storage Details](https://github.com/sharathk91/CS5551_Team10_LabAssignments/blob/master/Lab%20Assignment%203/Documentation/firebase%20storage%20details%20using%20email%20login.png)

**Changing Firebase Storage dynamically**

![Changed storage details at firebase](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/changed%20storage.png)

![After changing Details](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/after%20changing%20firebase%20storage.png)

![Uploading Image](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/Screenshot_20180228-195403.png)

![Media Upload](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/media%20future%20using%20firebase%20login.png)

![Watson API](https://github.com/sharathk91/CS5551_Team10_LabAssignments/blob/master/Lab%20Assignment%203/Documentation/Screenshot_20180228-145436.png)

![Twitter Authentication](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/Twitter%20Authentication.png)

![Twitter credentials](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/Twitter%20Login.png)

![Media futures using twitter](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/media%20%26%20api%20futures.png)

![After signed out](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%203/Documentation/Twitter%20home.png)