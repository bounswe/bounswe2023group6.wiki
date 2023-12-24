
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
- POST /annotation/create: This endpoint is used to create a new annotation. It takes an AnnotationDto as a request body.  
- GET /annotation/{id}: This endpoint is used to retrieve an annotation by its id.  
- GET /annotation/get-annotations-by-target/{targetId}: This endpoint is used to retrieve all annotations made on a specific target.  
- DELETE /annotation/{id}: This endpoint is used to delete an annotation by its id.