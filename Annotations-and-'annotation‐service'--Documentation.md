
### W3C Annotation Data Model
The W3C Annotation Data Model is a framework that allows annotations to be made on web resources. It provides a structured model and format to create, share, link, and classify annotations.  

### Key Components
- Annotation: An annotation is the central component of the model. It has a context, id, type, created timestamp, creator, motivation, body, and target.  
- Body: The body of an annotation is the content of the annotation itself. It can be text, image, video, etc.  
- Target: The target is the resource that the annotation is made on.  
- Selector: The selector is used to pinpoint the exact location of the annotation on the target resource.  
- Motivation: The motivation is the reason for creating the annotation. It could be commenting, tagging, etc.  

### Annotation Service
The annotation service is a RESTful API service that allows you to create, retrieve, and delete annotations.  
Key Endpoints
- POST /annotation/create: This endpoint is used to create a new annotation.  
- GET /annotation/{id}: This endpoint is used to retrieve an annotation by its id.  
- POST /annotation/get-annotations-by-target: This endpoint is used to retrieve all annotations made on a specific target with a body contains a json with parameter targetId and the value as its String id.  
- DELETE /annotation/{id}: This endpoint is used to delete an annotation by its id.

## Examples
- Examples for localhost, consider changing the url to use production version:

### Creating annotation
```curl
curl --location 'http://127.0.0.1:8080/annotation/create' \
--header 'Content-Type: application/json' \
--data '{
    "context": "http://www.w3.org/ns/anno.jsonld",
    "id": "annotationId",
    "type": "Annotation",
    "motivation": [
        "commenting",
        "annotating"
    ],
    "creator": "backendUser",
    "created": "2023-03-01T12:00:00",
    "body": [
        {
            "id": "bodyId",
            "type": "TextualBody",
            "value": "This is a post!",
            "format": "text/plain",
            "language": "en",
            "purpose": "commenting"
        }
    ],
    "target": {
        "id": "http://forum.com/posts/789",
        "format": "text/html",
        "language": "en",
        "selector": {
            "type": "TextPositionSelector",
            "start": 0,
            "end": 10
        }
    }
}'`

```
### Getting an annotation by targetId

```curl
curl --location 'http://127.0.0.1:8080/annotation/get-annotations-by-target' \
--header 'Content-Type: application/json' \
--data '{
    "targetId":"http://forum.com/posts/789"
}'

```

