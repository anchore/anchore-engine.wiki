The Anchore Engine can be accessed through a [CLI](https://github.com/anchore/anchore-cli) or via a RESTful API.


The API has been documented using the OpenAPI Specification (AKA Swagger) and the source can be found in the 
[swagger.yaml](https://github.com/anchore/anchore-engine/blob/master/anchore_engine/services/apiext/swagger/swagger.yaml) document within the external API service.

You can also browse our API on [SwaggerHub](https://app.swaggerhub.com/apis/anchore/anchore-engine/0.1.0)


The JSON definition for the API can be downloaded from a running Anchore Engine service at the following URI: **{servername:port}/v1/swagger.json** 

The Engine includes the Swagger UI allowing for the API to be viewed and tested within a web browser.
The UI can be accessed at the following URI: **{servername:port}/v1/ui**
