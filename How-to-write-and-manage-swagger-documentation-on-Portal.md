## Structure of Swagger File based on OAS 3.0.0 (OpenApi Specification) 
* We can write OpenAPI definitions in [YAML](https://en.wikipedia.org/wiki/YAML) or [JSON](https://en.wikipedia.org/wiki/JSON). But this documentation we will be applied YAML standard
### Metadata:
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/f90f2c05-73c2-4f10-a5f1-d099f282432c)
* The OpenAPI version defines the overall structure of an API definition – what you can document and how you document it.
* The info section contains API information: title, description (optional), version:
![image](https://github.com/FUNiX-Tech/Portal/assets/128832701/2aa59afd-929d-494c-a4aa-f2372c89f8cb)

* Title is your API name. description is extended information about your API. It can be [multiline](http://stackoverflow.com/a/21699210) and supports the [CommonMark](http://commonmark.org/help/) dialect of Markdown for rich text representation. version is an arbitrary string that specifies the version of your API (do not confuse it with file revision or the openapi version). 

  