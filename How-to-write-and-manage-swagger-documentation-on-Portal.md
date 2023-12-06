# Table of Contents
1. [Structure of Swagger File based on OAS 3.0.0 (OpenApi Specification)](#structure-of-swagger-file-based-on-oas-300-openapi-specification)
   1. [Metadata](#metadata)
   2. [Server](#server)
   3. [Tags](#tags)
   4. [Path](#path)
   5. [Parameters](#parameters)
   6. [Request Body](#request-body)
   7. [Responses](#responses)
   8. [Using $ref](#using-ref)
2. [Workflow and Management Swagger File on git and SwaggerHub](#workflow-and-management-swagger-file-on-git-and-swaggerhub)
   1. [Pull the latest Swagger file from Git on branch ____](#pull-swagger-file)
   2. [Edit swagger file](#edit-swagger-file)
   3. [Use swaggerhub-cli to manage file](#use-swaggerhub-cli-to-manage-file)
   4. [Check and verify](#check-and-verify)
   5. [Commit change to git](#commit-change-to-git)

# Link Swagger Doc: [Swagger UI docs](https://app.swaggerhub.com/apis-docs/PhanHoangAn/portal-api_swagger_documentation/1.0.0)
## Structure of Swagger File based on OAS 3.0.0 (OpenApi Specification) 
We can write OpenAPI definitions in [YAML](https://en.wikipedia.org/wiki/YAML) or [JSON](https://en.wikipedia.org/wiki/JSON). But this documentation we will be applied YAML standard

### Metadata:
The OpenAPI version defines the overall structure of an API definition – what you can document and how you document it.
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/68980ed7-7408-4307-aedd-239241e29643)
The info section contains API information: title, description (optional), version:
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/2aa59afd-929d-494c-a4aa-f2372c89f8cb)
Title is your API name. description is extended information about your API. It can be [multiline](http://stackoverflow.com/a/21699210) and supports the [CommonMark](http://commonmark.org/help/) dialect of Markdown for rich text representation. version is an arbitrary string that specifies the version of your API (do not confuse it with file revision or the openapi version). 

### Server:
The servers section specifies the API server and base URL. You can define one or several servers, such as localhost, develope, staging and production
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/ce9facd8-955d-443e-a676-33a6145414a4)

### Tags:
Swagger UI uses tags to group the displayed operation, you will defines list of global tags and assign it to every API operation to group them in one group. In terms of portal API, we will label list of tags by the module name.
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/61f49693-72a2-4c3d-93c5-5bf0a79b574c)

### Path:

The paths section defines individual endpoints (paths) in your API, and the HTTP methods (operations) supported by these endpoints. For example, get /api/student_organization/search_org can be described as:
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/444e168b-de18-45e7-bf50-0cebf71ba7be)
We can define some other information such as summary, description, operationId (Id of api path) to describe our api more detailed

### Parameters:
Operations can have parameters passed via URL path like (/users/**{userId}**), query string (/users?**role=admin**), headers (X-CustomHeader: Value) or cookies (Cookie: debug=0). You can define the parameter data types, format, whether they are required or optional, and other details. Like the example of search organization operation below:
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/f760bb6b-b348-4747-902f-09c28637b8da)
Note: Because parameter org_name is query string, so the value of "in" key is query. if this is path variable type, the value of "in" will be path.

### Request Body:
If an operation sends a request body, use the requestBody keyword to describe the body content and media type.
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/649f0dbf-974f-45b1-8432-bdd6c6fb8bd1)

### Responses:
For each operation, you can define possible status codes, such as 200 OK or 404 Not Found, and the response body schema. Schemas can be defined inline or referenced via [$ref](https://swagger.io/docs/specification/using-ref/). You can also provide example responses for different content types:
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/0d4285e8-f14a-4a17-9c9a-b2208c05676e)

### Using $ref:
When you document an API, it is common to have some features which you use across several of API resources. In that case, you can create a snippet for such elements in order to use them multiple times when you need it. With OpenAPI 3.0, you can reference a definition hosted on any location. It can be the same server, or another one – for example, GitHub, SwaggerHub, and so on. To reference a definition, use the $ref keyword, for example, i defines a reference schema for course enroll to use it in three api operations:
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/c7909d4c-4e45-4be9-95b2-6c541d8e4118)
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/a6ce0902-1088-40e3-ba67-11d47a56471c)

---------------
## Workflow and Management Swagger File on git and SwaggerHub
### Pull swagger file
 * Pull the lastest swagger file from git on branch **develop**
### Edit swagger file
 * Edit swagger file follow the structure and OAS 3.0.0 standard mention above
 * To check and validate yaml file which work on localhost as your expectation or not , please install "OPENAPI (Swagger) Editor" in VS code, it will offer a clear swagger UI to display your code.
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/b29e2ff8-f416-431c-a676-3fe4c55c6a15)
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/4d2c8ec3-99e3-427c-94f9-be4f0276e54c)
 *Note: you can leverage ChatGPT to translate from existing API in controllers of Odoo to format OAS 3.0.0 of Swagger file faster
### Use swaggerhub-cli to manage file
 *After updating your api documentation in swagger.yaml file, we will use swaggerhub-cli to update the swagger file to swaggerhub following all steps below:
 * Prerequisite: installed nodejs
 * Install swaggerhub-cli:
```
npm install -g swaggerhub-cli
```
 * Specify API key by this command:
```
swaggerhub configure
```
 * Specify the key here:

```
? SwaggerHub URL: https://api.swaggerhub.com
? API Key: 201029ac-3b1c-4639-80fd-ec51cf579e4a
```
 * Update an existing API docs:
```
swaggerhub api:update PhanHoangAn/portal-api_swagger_documentation/1.0.0 --file swagger.yaml 
```
_swagger.yaml : path of file swagger.yaml_

### Check and verify
 * Check and verify the change on [Swagger UI docs](https://app.swaggerhub.com/apis-docs/PhanHoangAn/portal-api_swagger_documentation/1.0.0) to make sure your alternation was applied.

### Commit change to git
 * After push and verify file to SwaggerHub sucessfully, please commit the change and push it on your branch, create the PR for merging the change to develop branch to store the change of the swagger.yaml file on github





 