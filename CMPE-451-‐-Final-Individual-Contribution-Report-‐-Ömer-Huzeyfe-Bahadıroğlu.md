## Status of Deliverables

List all deliverables as links. Specify the version numbers whenever applicable.

| Name               | Status                      | Notes         |
|--------------------|-----------------------------|---------------|
| Group Milestone Report | Completed | - |
| Progress based on teamwork | Completed| - |
| API Endpoints| Completed | - |
| User Interface / User Experience| Completed | - |
| Annotations| Completed | - |
| Scenarios| Completed | - |
| Use and Maintanence| Completed | - |
| Project Artifacts| Completed | - |
| Software| Completed | - |
| Individual Milestone Reports| Completed | - |




________
# API

## Service Endpoints Mapping

Here's a list of the service endpoints and their corresponding IP addresses and ports, along with the services they represent:

| Service Name | Domain Endpoint       | IP Address and Port        | Description  |
|--------------|-----------------------|----------------------------|--------------|
| Frontend     | game-lounge.com       | http://167.99.242.175:3000 | Frontend service |
| PgAdmin      | game-lounge.com:5000  | http://167.99.242.175:4000 | PostgreSQL admin interface |
| Backend      | game-lounge.com:9090  | http://167.99.242.175:8080 | Backend service |
| Annotation   | game-lounge.com:9091  | http://167.99.242.175:8081 | Annotation service |

## Game create request endpoint

### HTTP Request
`POST http://localhost:8080/game`

### Headers
- Content-Type: `multipart/form-data`

### Body
Use `form-data` for sending the data. Enter the following key-value pairs:

- **Key:** `request` - **Type:** Text
- **Key:** `image` -  **Type:** File

For the 'request' you can use below json text as value:

```json
{
  "title": "Undertale",
  "description": "A unique RPG where players have the power to spare or defeat monsters in a story-rich underground world.",
  "genres": ["Adventure"],
  "platforms": ["Computer", "PS", "XBOX"],
  "playerNumber": "Single",
  "releaseYear": 2015,
  "universe": "Fantasy",
  "mechanics": "Empty",
  "playtime": "6",
  "totalRating": 0,
  "countRating": 0,
  "averageRating": 0.0
}
```

### Sending the Request in Postman

1. Open Postman.
2. Set the method to `POST`.
3. Enter the URL `http://localhost:8080/game`.
4. Go to the `Headers` tab:
   - Ensure `Content-Type` is set to `multipart/form-data`.
5. Go to the `Body` tab:
   - Select `form-data`.
   - Enter the key-value pairs as specified above.
   - For the `image` key, select the image file to upload.
6. Click `Send` to make the request.


## Creating Looking for Group (LFG) endpoint

### HTTP Request
`POST http://localhost:8080/lfg`

### Headers
- Content-Type: `application/json`

### Body
Select `raw` and `JSON` format, and input the following JSON object:

```json
{
  "title": "Looking for pro players",
  "description": "We need a midlaner and toplaner for the LOL",
  "requiredPlatform": "PC",
  "requiredLanguage": "English",
  "micCamRequirement": true,
  "memberCapacity": 5,
  "gameId": null,
  "tags": ["LOL", "Moba"]
}
```

## Creating a forum post endpoint

### HTTP Request
`POST http://localhost:8080/forum/posts`

### Headers
- Content-Type: `application/json`

### Body
Select `raw` and `JSON` format, and enter the following JSON object:

```json
{
  "title": "Mastering Fortnite Building: A Beginner's Guide",
  "content": "New to Fortnite or struggling with building? This guide breaks down the basics of building structures, advanced techniques, and how to gain the high ground in intense battles.",
  "category": "GUIDE",
  "tags": ["fortnite", "guide"]
}
```


