## Ömer Bahadıroğlu

### Issues and Documentation
- [Learning Flask and Git #164](https://github.com/bounswe/bounswe2023group6/issues/164)
- [Researching and implementing PokemonApi #176](https://github.com/bounswe/bounswe2023group6/issues/176)
- [Creating an UI for PokemonApi #189](https://github.com/bounswe/bounswe2023group6/issues/189)
- [Creating unittests for PokemonApi #204](https://github.com/bounswe/bounswe2023group6/issues/204)
- [Creating an individual contribution report #210](https://github.com/bounswe/bounswe2023group6/issues/210)

### Third Party URIs
- **Name:** PokeAPI
- **Route:** `https://pokeapi.co/api/v2/pokemon/{pokemon_name}`
- **Description:** This API is used to fetch the information of a Pokemon when the user enters the Pokemon name.

### API Functions
- **Name:** pokemon_page
- **Route:** `/pokemon`
- **Description:** This endpoint serves a Pokemon page and fetches Pokemon data from the PokeAPI. In the GET method, it simply renders the 'pokemon.html' page. However, in the POST method, it accepts a 'poke_name' from the form data, which it uses to request data from the PokeAPI. If the response from the PokeAPI is successful (HTTP status code 200), it processes the JSON response to create a Pokemon instance and render the 'pokemon.html' page with the Pokemon data. If the response from the PokeAPI is not successful, it renders the 'pokemon.html' page with an error message.
- **Code**
```python
@app.route("/pokemon", methods=["GET", "POST"])
def pokemon_page():
    if request.method == "GET":
        return render_template("pokemon.html")
    else:
        pokemon_name = request.form.get("poke_name")
        if pokemon_name == "":
            return render_template("pokemon.html", error="Please enter a pokemon name ")
        url = f"https://pokeapi.co/api/v2/pokemon/{pokemon_name.lower()}"
        response = requests.get(url)
        if response.status_code == 200:
            data = response.json()
            pokemon = Pokemon(
                name=data["name"], height=data["height"], weight=data["weight"]
            )
            return render_template("pokemon.html", response=pokemon)
        else:
            return render_template(
                "pokemon.html", error="Something went wrong. (Maybe wrong poke name) "
            )
```
___
- **Name:** save_pokemon
- **Route:** `/pokesave`
- **Description:** This endpoint allows users to save a Pokemon's data to their account. It accepts 'name', 'weight', and 'height' from the form data. If the Pokemon already exists in the user's account, it renders the 'pokemon.html' page with an error message. Otherwise, it creates a new Pokemon instance with the provided data and the current user's id, adds it to the session, commits the session, and renders the 'pokemon.html' page with a success message and the Pokemon data.
- **Code**
```python
@app.route("/pokesave", methods=["POST"])
def save_pokemon():
    poke_name = request.form.get("name")
    poke_weight = request.form.get("weight")
    poke_height = request.form.get("height")

    pokemon = Pokemon.query.filter_by(name=poke_name).first()
    if pokemon:
        return render_template(
            "pokemon.html",
            error="This pokemon is already owned by you or someone else!",
        )

    temp_poke = Pokemon(
        name=poke_name, height=poke_height, weight=poke_weight, user_id=current_user.id
    )
    session.add(temp_poke)
    session.commit()
    return render_template(
        "pokemon.html",
        response=temp_poke,
        succeed_message="Congrats! This pokemon is now yours.",
    )
```
___
### Unit Tests
The below tests were implemented for the project:

```python
def test_signup(client):
    ...

def test_login(client):
    ...

def test_invalid_login(client):
    ...

def test_pokemon_page_get(client):
    ...

def test_pokemon_page_post_pikachu(client):
    ...

def test_pokemon_page_post_ditto(client):
    ...

def test_logout(client):
    ...

def test_clean(session):
    ...
```

### Sample Calls
A sample call to the Pokemon Page function:

**Request**
```python
requests.post('/pokemon', data={'poke_name': 'pikachu'})
```
**Response**
```python
{
  "status_code": 200,
  "json": {
    "name": "pikachu",
    "height": 4,
    "weight": 60
  }
}
```

### Other Work
Additionally, I learned Flask and Git as part of my contribution to this project.

### Challenges
One of the major challenges was learning and understanding Flask and Git. The initial setup was a bit of a hurdle but once I got the hang of it, things got smoother. Implementing the Pokemon API also had its challenges due to the need for accurate parsing of the returned JSON data.

