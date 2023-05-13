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
``` python
@app.route("/weather", methods=["GET", "POST"])
def weather():
    if request.method == "POST":
            city = request.form.get("city")
            if city == "":
                return render_template("weather.html", error="City cannot be empty!")
            else:
                try:
                    weather_info = get_weather_info(city)
                    return render_template("weather.html", response=weather_info)
                except:
                    return render_template("weather.html", error="Not found! Try with a different city name.")
                
    else:
        return render_template("weather.html")
```

get_weather_info - GET: 
This function receive city information from weather() function, receive api key from environt variables then make api call with following uri:
- https://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric
If no errors occured, this api call returns data in JSON format. This function create Weather variable from data then returns Weather variable.
``` python
def get_weather_info(city):
    api_key = os.environ[
    "API_KEY_WEATHERAPP"
    ]
    url = f"https://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric"
    response = requests.get(url)
    data = response.json()
    weather = Weather(
        city=data["name"],
        condition=data['weather'][0]['main'],
        temp=data['main']['temp'],
        pressure=data['main']['pressure'],
        humidity=data['main']['humidity']
    )
    return weather
```

save_weather - POST: 
This function adds the weather information to the database using with using user id. To accomplish this, a call is made in the weather() and get_weather_info functions. From the data received in function and api calls, the city, condition, temperature, pressure, and humidity information are recieved and stored in the database along with the user's id. If data is not privided, it returns an error. The route used for this function is /api/weathersave
``` python
@app.route("/weathersave", methods=["POST"])
def save_weather():
    city_name=request.form.get("city")
    cond=request.form.get("condition")
    temperature=request.form.get("temp")
    press=request.form.get("pressure")
    hum=request.form.get("humidity")
    
    weather=Weather.query.filter_by(
        user_id=current_user.id,
        city=city_name
    ).first()
    
    if weather:
        return render_template(
            "weather.html",
            error="You have already added weather information about this city!"
        )
    response=Weather(
        city=city_name,
        condition=cond,
        temp=temperature,
        pressure=press,
        humidity=hum,
        user_id=current_user.id
    )
    session.add(response)
    session.commit()
    return render_template(
        "weather.html",
        response=response,
        succeed_message="Added successfully."
    )
```

## Unit Test
- this function signs up a new user:
``` python
def test_signup(client):
    client.post('/signup', data=dict(
        username=TEST_USER, password=TEST_USERPASS, password_confirm=TEST_USERPASS
    ), follow_redirects=True)
    user = User.query.filter_by(username=TEST_USER).first()
    assert str(user.username) == TEST_USER

```

- this function makes a valid login operation:
``` python
def test_login(client):
    client.post("/login", data=dict(
        username=TEST_USER, password=TEST_USERPASS
    ), follow_redirects=True)
    response = client.get("/")
    assert response.status_code == 200

```
- this function makes an invalid login operation:
``` python
def test_invalid_login(client):
    client.post("/login", data={"username": "not_logged_username", "password": "not_logged_username_password"})
    response = client.get("/")
    assert response.status_code == 302

```
- this function posts a valid data to the database:
``` python
def test_weatherapp_post(client):
    response = client.post("/weather", data=dict(
        city="Istanbul",
    ), follow_redirects=True)
    assert response.status_code == 200

```
- this function tries to post an ivalid data to the database:
``` python
def test_weather_post_invalid(client):
    response = client.post("/weather", data=dict(
        city="",
    ), follow_redirects=True)
    assert response.status_code == 200

```
- this function clears the weather data from the database:
``` python
def test_cleanweather(session):
    user = User.query.filter_by(username=TEST_USER).first()
    weather=Weather.query.filter_by(
        user_id=user.id,
    ).first()
    if weather:
        session.delete(weather)
        session.commit()

```
- this function does the log out operation:
``` python
def test_logout(client):
    client.post("/login", data=dict(
        username=TEST_USER, password=TEST_USERPASS
    ), follow_redirects=True)
    client.get("/logout", follow_redirects=True)
    response = client.get("/")
    assert response.status_code == 302

```
- this function cleans the database:
``` python
def test_clean(session):
    user = User.query.filter_by(username=TEST_USER).first()
    if user:
        session.delete(user)
        session.commit()

```


## Example API Calls
this link show sample calls for openweathermap api for [current weather data](https://openweathermap.org/current) 

## Others
I  have reviewed my team's work and merge some of the api implementations to the practice app.

## Challenges
Even though implementing an API is not a new thing for me, I am new to the backend development with Flask and python. I have encountered many internal server errors while implementing weather app. 










