### Important Issues Related to the Practice Application

* Learning Flask framework and Git [#154](https://github.com/bounswe/bounswe2023group6/issues/154)
* Researching about to Google Maps API [#163](https://github.com/bounswe/bounswe2023group6/issues/163)
* Implementing Google Maps API [#163](https://github.com/bounswe/bounswe2023group6/issues/163)
* Creating unit tests on Google Maps API [#202](https://github.com/bounswe/bounswe2023group6/issues/202)


### The name, route, and description of utilized third-party URIs

The API name used is [Google Maps API](https://console.cloud.google.com/google/maps-apis/), which provides location information about any address. Users of this API can quickly get location data with the help of this API and easily get all the information about the location of the relevant place. While doing this, latitude and longitude values are obtained and displayed on the map by using the gmaps.geocode() function of the googlemaps library.


### The name, route, and description of the created API functions

I wrote 3 endpoints. Thanks to these endpoints, I was able to access my application, search for any address, save any address to favorites and access favorite addresses.
* The first is the endpoint named "/show_map". I can search any address with this endpoint. If there is an address I am looking for, it shows this address on the map, if it is an invalid address, it informs the user that there is no such address.
* My second endpoint is the endpoint named "/add_location_to_favorites". Thanks to this endpoint, I can save the address I am looking for in my favorites.
* My third endpoint is the endpoint named "/show_all_favorite_locations". Thanks to this endpoint, I can access the addresses I added to my favorites before.

I will introduce my application with photos below.

After logging into the web application, please register if you do not have an account; If using the endpoint named "/show_map" the following page will appear. Here is a text box that needs to be filled.
![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/4585dde0-2b7d-4512-87ef-eebf22185470)

 After typing the address you want to search in the relevant text box, you can access the map equivalent of the address you typed by clicking the "show map" button.
![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/b4de4822-14d8-4f99-b635-58ca187a47f7)

If you want to add any address to your favorites and then access this address easily, you can save the relevant address to your favorites by clicking the "add to location to favorites" button. This button directs you to the "/add_location_to_favorites" endpoint and saves the relevant address in the database.
![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/46888b86-814d-4f9d-b8aa-2cb84f084391)

Then, when you click on the "show all favorite locations" button to access your favorite addresses, you will be directed to the "/show_all_favorite_locations" endpoint and you can access your favorites quickly.
![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/a683b975-67af-43a5-9da4-0c8cec1463e3)


### Here are the main codes I wrote for Google Maps API:

This is my database table for recording favorite locations.

![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/91d6a6bb-7c28-41e3-aade-506ef123d65f)

These are the my application's codes.

![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/1efe53f9-aeeb-4694-9429-c7d8cf666a0f)
![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/bda9b4a4-6dbb-4898-9648-19f07b758f79)
![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/661256c5-9b6b-4b8f-9289-1f6ac294f75d)
![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/e5fd5cd3-75d7-49b8-a769-003230cdb6a8)
![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/471d2c1e-c261-46c5-b6d0-8823a1bd3978)
![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/2eb5797d-3a7d-4d6e-8c3d-0437e8c4e26b)


### Description of the unit tests

In test_location_api.py, the functions relating to login operation was prepared by Erkam. I used those codes because I need to use a user id when I want to CRUD operations on LocationTable in the database for unique users. Below images  are test codes for searching for correct and incorrect addresses, accessing favorite addresses, adding addresses to favorites. These tests make requests to the endpoints, respectively, and distinguish whether there is an error according to the status of the returned response.

![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/b9dc75de-4db8-4339-a6c1-c39a260855e7)


### Sample Calls
I'm using Postman to display requests and responses.
![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/be6f77b0-2b86-4ffe-aaa9-80aa44c62170)
![image](https://github.com/bounswe/bounswe2023group6/assets/113240964/85de46a1-61b4-4798-9bbb-dcb8b427d755)



### Describe any challenges you met during the implementation

Since I did not know the Flask framework before, I had a hard time with this at first. I also had difficulties because I did not have experience in the testing part.




