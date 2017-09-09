During the analysis of container images the Anchore Engine performs deep inspection, collecting data on all artifacts in the image including files, operating system packages and software artifacts such as Ruby GEMs and Node.JS NPM modules.

The `image content` command can be used to return detailed information about the content of the container image.

    anchore-cli image content INPUT_IMAGE CONTENT_TYPE

The `INPUT_IMAGE` can be specified in one of the following formats:
* Image Digest
* Image ID
* Registry/repo:tag

The `CONTENT_TYPE` can be on of the following types:
* os : Operating System Packages (Alpine APK, DEB, RPM)
* files : All files in the image
* npm : Node.JS NPM Modules
* gem: Ruby GEMs

eg.
    anchore-cli image content debian:latest files 
