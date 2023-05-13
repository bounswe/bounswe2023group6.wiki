## Issues and tasks related to the Practice Application
- Learning Flask API and Git [#158](https://github.com/bounswe/bounswe2023group6/issues/158).
- Researching and implementing Weather App API [#178](https://github.com/bounswe/bounswe2023group6/issues/178).
- Writing unit test.
- Designing frontend section.

## Third-Party URIs
I have used OPENWEATHERMAP API, which is an API for getting weather data. This API allows retrieving weather information with respect to city that entered. It provides data such as weather condition, temperature, pressure, and humidity information which I make use of.

To make the API call, I used the following call:
- https://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric"

This uri is used to send a http request to the openweathermap API. {city} parameter represents the city entered.
To learn more about the API, you can visit this [link](https://openweathermap.org/api).

## API Functions
I have written three functions, one for GET requests and two for POST request. These functions are as follows:

weather - POST: 
This function retrieves the city information from form element in front-end. Then send this data to the get_weather_info() function in try except section. If no errors occured, it renders data on front-end. If there are any errors, it send error message to front-end. 

get_weather_info - GET: 
This function receive city information from weather() function, receive api key from environt variables then make api call with following uri:
- https://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric
If no errors occured, this api call returns data in JSON format. This function create Weather variable from data then returns Weather variable.

save_weather - POST: 
This function adds the weather information to the database using with using user id. To accomplish this, a call is made in the weather() and get_weather_info functions. From the data received in function and api calls, the city, condition, temperature, pressure, and humidity information are recieved and stored in the database along with the user's id. If data is not privided, it returns an error. The route used for this function is /api/weathersave

## Unit Test

## Example API Calls
this link show sample calls for openweathermap api for [current weather data](https://openweathermap.org/current) 

## Others
I  have reviewed my team's work and merge some of the api implementations to the practice app.

## Challenges
Even though implementing an API is not a new thing for me, I am new to the backend development with Flask and python. I have encountered many internal server errors while implementing weather app. 










