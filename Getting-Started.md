If you have not yet installed and started the Anchore Engine please [Start Here](Installation).

# Accessing the Anchore Engine

The Anchore engine exposes two RESTful web service: 
- API Service : The public interface to the Anchore Engine providing APIs to allow management and inspection of images, policies, subscriptions and registries.
- Kubernetes WebHook : An optional service exposing the Kubernetes [Image Policy WebHook](https://kubernetes.io/docs/admin/admission-controllers/#imagepolicywebhook) API.

While the Anchore Engine can be accessed directly through the REST API the simplest way to interact with the Anchore Engine is using the [Anchore CLI](https://github.com/anchore/anchore-cli).

The Anchore CLI can be installed using the Python pip command. See [Anchore CLI installation ](https://github.com/anchore/anchore-engine/wiki/Installing-Anchore-CLI) instructions.

## Configuring the Anchore CLI

By default the Anchore CLI will try to connect to the Anchore Engine at http://localhost/v1 with no authentication.
The username, password and URL for the server can be passed to the Anchore CLI as command line arguments.

    --u   TEXT   Username     eg. admin
    --p   TEXT   Password     eg. foobar
    --url TEXT   Service URL  eg. http://localhost:8228/v1
   
Rather than passing these parameters for every call to the cli they can be stores as environment variables.

    ANCHORE_CLI_URL=http://myserver.example.com:8228/v1
    ANCHORE_CLI_USER=admin
    ANCHORE_CLI_PASS=foobar

All examples in the documentation will presume that the environment variables has been configured with the appropriate URL, username and password.

