### Links to essential issues (git issues)

* Researching about world time API [#151](https://github.com/bounswe/bounswe2023group6/issues/151)
* Creating a Web UI [#156](https://github.com/bounswe/bounswe2023group6/issues/156) 
* Requesting API supporting the GET and POST methods to show world time [#157](https://github.com/bounswe/bounswe2023group6/issues/157)
* Creating database and login page in practice-app [#168](https://github.com/bounswe/bounswe2023group6/issues/168)
* Keep the last world time API request [#171](https://github.com/bounswe/bounswe2023group6/issues/171)
* Creating unit tests on WorldTime API [#173](https://github.com/bounswe/bounswe2023group6/issues/173)
* Change database structure [#179](https://github.com/bounswe/bounswe2023group6/issues/179)
* Documentation of how to use World Time API [#183](https://github.com/bounswe/bounswe2023group6/issues/183) 


### The name, route, and description of utilized third-party URIs

The API name used is [Time Zone API](https://timeapi.io), which provides a full range of capabilities for programmers and companies needing to manage time across several locations. Users of this API may quickly get time zone data, convert time across time zones, and keep track of daylight saving time with the help of this API.

There are [routes](https://timeapi.io/swagger/index.html) provided by Time Zone API. I used two of them, as shown below. The former accepts a time zone parameter (Example: Europe/Amsterdam) and returns local time information in JSON format. The latter is about the post method accepting a JSON, including dateTime and languageCode values, and responses as JSON, including time information with a natural language according to languageCode given. 
![Screenshot 2023-05-12 at 13 48 40](https://github.com/bounswe/bounswe2023group6/assets/74921213/b27a3b2b-afaf-4e31-b55e-1d719ff46fb1)

### The name, route, and description of the created API functions

After logging into the web app, remember that if you don't have an account, please sign up; then the below page will be seen if using the endpoint named /worldtime. Here, there are two text boxes needed to be filled. The first is about time zone, and the second is about language code. If you don't know how to type a time zone, look at the [link](https://timezonedb.com/time-zones). After typing a timezone to the relevant textbox, you have to fill the language code area by writing one of the language codes, which is tr for Turkish, en for English, de for German, fr for French, it for Italian, es for Spain. 
![Screenshot 2023-05-12 at 00 30 27](https://github.com/bounswe/bounswe2023group6/assets/74921213/245734a7-92e1-4899-8549-83c1e3dc7934)

Let's do one exercise by typing Europe/Monaco as time zone and tr as Turkish language code. After clicking the search button, you can see the local time in Monaco with the preferred language. 
![Screenshot 2023-05-12 at 00 43 56](https://github.com/bounswe/bounswe2023group6/assets/74921213/e5e2d6a0-e353-4877-9c2d-0c9e3e51bda7)

The response to this request will be recorded in the database with your account, which is technically the user id. This means that if you use this API next time, you can see the same time zone, which is Europe/Monaco, and the language code, which is tr again shown below.   
![Screenshot 2023-05-12 at 00 53 02](https://github.com/bounswe/bounswe2023group6/assets/74921213/06d548d9-be18-4d23-b8ec-67d8e7682427)

Here are the main codes I wrote for world time API. 
![Screenshot 2023-05-12 at 15 44 21](https://github.com/bounswe/bounswe2023group6/assets/74921213/a6b2be75-b55e-40e4-a514-3a06f672b3db)
![Screenshot 2023-05-12 at 15 44 40](https://github.com/bounswe/bounswe2023group6/assets/74921213/8c5504c9-63d4-499e-b7b2-29fb1ff01320)
![Screenshot 2023-05-12 at 15 51 44](https://github.com/bounswe/bounswe2023group6/assets/74921213/d900078e-ec01-4510-8f3f-6e5c2cd3f975)
![Screenshot 2023-05-12 at 15 51 58](https://github.com/bounswe/bounswe2023group6/assets/74921213/9441663c-ad60-4917-8c75-6cda1e44730e)


### Description of unit tests

In test_worldtime.py, the functions relating to login operation was prepared by Erkam. I used those codes because I need to use a user id when I want to CRUD operations on WorldTimeTable in the database for unique users. The below image represents creating a record relating world time response for a test user, named _practiceapp_, to the database. 

![Screenshot 2023-05-12 at 16 44 45](https://github.com/bounswe/bounswe2023group6/assets/74921213/f48c39af-9322-4896-8387-cf9c5752ea2a)
To delete this record in WorldTimeTable in the database, I applied this unit test. 
![Screenshot 2023-05-12 at 16 27 08](https://github.com/bounswe/bounswe2023group6/assets/74921213/bcf25dd8-6989-4dd4-8e31-ae18e06bfad1)

The below image has to do with testing edge cases relating to provided wrong parameters. 
![Screenshot 2023-05-12 at 16 48 49](https://github.com/bounswe/bounswe2023group6/assets/74921213/02182c76-6843-4bff-a67b-cd4ddd222cf1)

Lastly, while Erkam is preparing unit tests about login, he skipped the critical test, which is the logout test. If we don't add this test, the login session is ever alive on the web app. That's why I added this test below to other login tests prepared by Erkam.
![Screenshot 2023-05-12 at 16 56 20](https://github.com/bounswe/bounswe2023group6/assets/74921213/bee9272f-9959-4c9b-8445-2179bf84aa5c)

###  Sample calls

You can see two examples of detailed responses of the get method and post method using the DateTime parameter returning the above get method:
![Screenshot 2023-05-12 at 17 44 43](https://github.com/bounswe/bounswe2023group6/assets/74921213/ddfa6143-6e39-4b43-81c3-0e6f18eebb71)
![Screenshot 2023-05-12 at 17 46 55](https://github.com/bounswe/bounswe2023group6/assets/74921213/32ef6644-6c65-4f02-a698-6fbfcffbf516)

### Significant work related to DB and Login Page
I initialized the database by using the SqlAlchemy.ORM. This helps us eliminate SQL queries directly on the code; instead, you could write all SQL queries with the idea of object class relationship provided SqlAlchemy.ORM. You can see my studies about the database in the issues, namely [#168](https://github.com/bounswe/bounswe2023group6/issues/168) and [#179](https://github.com/bounswe/bounswe2023group6/issues/179). So, we could record some information responding from get methods we used by using login information. Such features are provided in the codes I wrote, shown below. 
![Screenshot 2023-05-12 at 18 32 55](https://github.com/bounswe/bounswe2023group6/assets/74921213/087fc729-5b63-4190-9314-772b75ffff82)
![Screenshot 2023-05-12 at 18 33 07](https://github.com/bounswe/bounswe2023group6/assets/74921213/6be1ad43-2484-4b39-b413-7d463ed775f3)
The login page I prepared provides a nice feature to record some information based on user information according to login. For the excellent usage of login, I used the _wtform_ and _flask_login_ module, which controls the validation of input of username and password. To hide the password entered by a user in the case that this user signed up, I used hashed password mechanism provided _werkzeug.security_ module. 

### Describe any challenges you met during the implementation
It was very difficult to perform the unit tests in the Implementation section. Because all the endpoints in the structure we have prepared must be the login process before working. I couldn't do this part. Thanks to Erkam solved this problem.



