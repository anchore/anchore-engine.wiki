If you have not yet created or synchronized policies then refer to the following [page](https://github.com/anchore/anchore-engine/wiki/Working-with-Policies)

***

The `evaluate` command can be used to evaluate a given image for policy compliance.

The image to be evaluated can be in the following format:
* Image Digest
* Image ID
* registry/repo:tag

For example:

    $ anchore-cli evaluate check debian:latest

    Image Digest: sha256:427752aa7da803378f765f5a8efba421df5925cbde8ab011717f3642f406fb15
    Full Tag: docker.io/debian:latest
    Status: fail
    Last Eval: 2017-09-02T15:19:55
    Policy ID: 715a6056-87ab-49fb-abef-f4b4198c67bf
