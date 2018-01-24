If you have not yet installed and started the Anchore Engine please [Start Here](Installation).

# Accessing the Anchore Engine

The Anchore engine exposes two RESTful web services: 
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

Or the credentials can be stored in a configuration file stored in the user's home directory.
The file should be stored in the following location: $HOME/.anchore/credentials.yaml

    default:
            ANCHORE_CLI_USER: 'admin'
            ANCHORE_CLI_PASS: 'foobar'
            ANCHORE_CLI_URL: 'http://localhost:8228/v1'



All examples in the documentation will presume that the environment variables has been configured with the appropriate URL, username and password.

## Anchore Engine Initialization
When the Anchore Engine runs it will begin to synchronize security feed data from Anchore's SaaS service. [CVE](http://cve.mitre.org/) data for Linux distributions such as Alpine, CentOS, Debian, Oracle, Red Hat and Ubuntu will be downloaded. The initial sync may take over 10 minutes depending on the speed of your network connection. 
During this time images may be queued for analysis however the analysis will not be completed until full CVE data has been downloaded.

## Adding images to Anchore Engine

The `image add` command instructs the Anchore Engine to pull(download) and analyze an image from a registry.

    anchore-cli image add docker.io/library/alpine:latest

The Anchore Engine will attempt to retrieve metadata about the image from the Docker registry and if successful will initiate a pull of the image and queue the image for analysis.
The command will output details about the image including the image digest, image ID, and full name of the image.

    Image Digest: sha256:96edf37370df96d2a4ee1715cc5c7820a0ec6286551a927981ed50f0273d9b43
    Analysis Status: not_analyzed
    Image Type: docker
    Dockerfile: None
    Image ID: c73c7527c03a13729a6bba88a3251c95629e8036c0ccf17dadefb4c5f077a315

    Full Tag: docker.io/library/mysql:latest

For an image that has not yet been analyzed the status will appear as _not_analyzed_ once the image has been downloaded it will be queued for analysis. When the analysis begins the status will be updated to _analyzing_ after which the status will update to _analyzed_.

The image type is shown as `docker`, future releases will support the analysis of OCI formatted images.

If the Dockerfile is available then it can be specified as an optional command line argument. The Anchore Engine will attempt to derive the Dockerfile from the image however using the original Dockerfile add extra metadata to Anchore's analysis that can be leveraged in image analysis and policy evaluation.

    anchore-cli image add myrepo.example.com:5000/app/webapp:latest --dockerfile=/path/to/Dockerfile


## Image Tags

In the previous example we added `docker.io/library/mysql:latest` which, at the time of writing, had the following image ID: `c73c7527c03a13729a6bba88a3251c95629e8036c0ccf17dadefb4c5f077a315`

If we attempted to add a tag that mapped to the same image, for example `docker.io/library/mysql:5` the Anchore Engine will detect the duplicate image ID and return a details of all tags matching that image id / digest.

    Image Digest: sha256:96edf37370df96d2a4ee1715cc5c7820a0ec6286551a927981ed50f0273d9b43
    Analysis Status: analyzed
    Image Type: docker
    Dockerfile: None
    Image ID: c73c7527c03a13729a6bba88a3251c95629e8036c0ccf17dadefb4c5f077a315
    Full Tag: docker.io/library/mysql:5
    Full Tag: docker.io/library/mysql:latest


To manage the Docker Registries that the Anchore Engine will access refer to : [Registries](https://github.com/anchore/anchore-engine/wiki/Registries)

Or continue to [Working with Images](https://github.com/anchore/anchore-engine/wiki/Working-with-Images)






