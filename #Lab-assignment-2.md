Name: Sharath Koppu,Class ID- 13,Team 10-2
Technical partner Details:
Name: Aravind Sheri,Class ID- 36,Team 10-2

Contribution:
Aravind: 1.b,2,3 and 5 (50%)
Sharath: 1.a,4 (50%)
#Assignment2
Login and Registeration 
Steps for creating the login and registeration page through web application
1. Created a Login page containing username,password and submit button
2. user can enter username,password and login to the application by registering his details in the register form
3. User can also login through the google api and redirect to the main page
Code:
`function onSignIn(googleUser) {

    var profile = googleUser.getBasicProfile();
    console.log('ID: ' + profile.getId());
    console.log('Name: ' + profile.getName());
    console.log('Image URL: ' + profile.getImageUrl());
    console.log('Email: ' + profile.getEmail());
    var id_token = googleUser.getAuthResponse().id_token;
    console.log("ID Token: " + id_token);
    localStorage.setItem("fname",profile.getName());
    localStorage.logouturl = "";
    window.location.href = "main.html";

}`
4. If the user is logging through the register form,the details will be stored in the local storage of the browser
code:
`else
        {
            alert("Thankyou For Registering.Now you can login with the username  and password created above");
            localStorage.setItem("fname",firstname.value);
            localStorage.setItem("lname",lastname.value);
            localStorage.setItem("username",uname.value);
            localStorage.setItem("password",pwd.value);
            localStorage.setItem("pn",phone.value);
            localStorage.setItem("eml",email.value);
            localStorage.setItem("cty",city.value);
            localStorage.setItem("ads",address.value);
            localStorage.setItem("pcode",postelcode.value);
            localStorage.setItem("ste",state.value);

        }`
5. while the user is entering his username/password, we are checking the details with the local storage details If it matches then we are directing to the main page else throwing an alert message with invalid password/credentials
code:
`function validateLoginDetails(){
    var name = document.getElementById("name").value;
    var pwd = document.getElementById("pwd").value;
    var storeduname = localStorage.getItem("username");
    var storedpwd = localStorage.getItem("password");

    if(storeduname == name && storedpwd == pwd )
    {

        localStorage.logouturl = "index.html";
        window.location = "main.html";

    }
    else{
        alert("Invalid username or password");
    }
}`
6.validation is done for the register form too The entire validation is done through Java scripts
7.After logging to the home page, we used the Google knowledge services API and flicker Image search API to build an mashup application
8. when the user enters any details in the search box, we are bringing the top 5 articles from the google knowledge graph API and showing it on the screen

9.Along with that we are also showing the Top 1st searched image from the flickr API flicker sends 2000 images but am showing only 1 image to the user
The following is the code to fetch the articles and images:
code:
`function getDetails() {
    var item = document.getElementById("search").value;
    var service_url = 'https://kgsearch.googleapis.com/v1/entities:search';
    var flurl = "https://api.flickr.com/services/rest/?method=flickr.photos.search&api_key=e6a94c874098f33fa97030ad20133718&text="+item+"&per_page=1&format=json";
    var params = {
        'query': item,
        'limit': 5,
        'indent': true,
        'key' : 'AIzaSyCuyrdAtMvA-t4YK-FL7BQTQLA4tSJIfaI',
    };
    document.getElementById("notes").innerHTML = "";
    $.getJSON(service_url + '?callback=?', params, function(response) {
        console.log(response);
        $.each(response.itemListElement, function(i, element) {
            $('<p>', {text:element['result']['name']}).appendTo(document.getElementById("notes"));

        });
        document.getElementById("head2").style.visibility ="visible";
        });
    $.getJSON(flurl,'nojsoncallback=1',function(response) {
        console.log(response);
        var farmid =response.photos.photo[0].farm;
        var serverid = response.photos.photo[0].server;
        var id = response.photos.photo[0].id;
        var secretid =response.photos.photo[0].secret;
        var des =response.photos.photo[0].title;
        var srcimg = "https://farm"+farmid+".staticflickr.com/"+serverid+"/"+id+"_"+secretid+".jpg";
        document.getElementById("showimage").style.visibility ="visible";
        document.getElementById("head1").style.visibility ="visible";
        document.getElementById("showimage").src = srcimg;
        });


}`
10.The above code hits the API of google and flicker to get the details of content searched
11.In the About page of website, we have given our project problem statement and solutions to the problem
12.In the contact page of website we have given the project team details of individuals
13.When logout is clicked it logs out and redirects to the login page
code:
`function Logout() {
    if(localStorage.getItem("logouturl")== ""){signOut();}
    else {document.getElementById("log").href = localStorage.getItem("logouturl");}

}`
14.when logout is clicked if signed in through Google signin then it logs out of the google account from the application and redirects to the main page
code:
`function signOut() {

    gapi.auth2.init({client_id: '1088887293043-2btnu5h68vcqiupkd57fjf3vo01qsvlk.apps.googleusercontent.com'});
    var auth2 = gapi.auth2.getAuthInstance();
    auth2.signOut().then(function () {

        window.location.href="index.html";
        document.getElementById("log").href = "index.html";

    });
}`

Screenshots:
![Login Page](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%202/Documentation/login.png)
![Register Page](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%202/Documentation/register%20form.png)
![Validation for register](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%202/Documentation/validation%20for%20register%20form.png)
![Register successful](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%202/Documentation/registeration%20successful.png)
![Login with register details](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%202/Documentation/login%20with%20register%20details.png)
![Loginwith wrong credentials](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%202/Documentation/login%20with%20wrong%20details.png)
![Login with google](https://github.com/sharathk91/CS5551_Team10_LabAssignments/blob/master/Lab%20Assignment%202/Documentation/logging%20with%20google.png)
![Google pre login](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%202/Documentation/google%20pre%20login.png)
![Using Google login](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%202/Documentation/google%20login.png)
![About Page](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%202/Documentation/about.png)
![Contact Page](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%202/Documentation/contact.png)
![After logout](https://raw.githubusercontent.com/sharathk91/CS5551_Team10_LabAssignments/master/Lab%20Assignment%202/Documentation/after%20logout.png)

References: Google API, Flicker API,Stack Overflow,W3Schools,Youtube,Bootstrap templates