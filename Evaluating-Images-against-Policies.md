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

By default only the summary of the evaluation is shown. Passing the `--detail` parameter will show the policy checks that raised warnings or errors.

    $ anchore-cli evaluate check debian:latest

    Image Digest: sha256:427752aa7da803378f765f5a8efba421df5925cbde8ab011717f3642f406fb15
    Full Tag: docker.io/debian:latest
    Status: fail
    Last Eval: 2017-09-02T15:19:55
    Policy ID: 715a6056-87ab-49fb-abef-f4b4198c67bf

    Gate                   Trigger              Detail                                                                                                                                         Status        
    DOCKERFILECHECK        NOHEALTHCHECK        Dockerfile does not contain any HEALTHCHECK instructions   
    ANCHORESEC             VULNHIGH             HIGH Vulnerability found in package - mount (CVE-2016-2779 - https://security-tracker.debian.org/tracker/CVE-2016-2779)                        stop          
    ANCHORESEC             VULNHIGH             HIGH Vulnerability found in package - libuuid1 (CVE-2016-2779 - https://security-tracker.debian.org/tracker/CVE-2016-2779)                     stop        

In this example we specified library/repo:tag which could be ambiguous. At the time of writing the image Digest for `library/debian:latest` was `sha:256:427752aa.....` however previously different images may have been tagged as `library/debian:latest`. 
The `--show-history` parameter can be passed to show historic evaluations based on previous images or previous policy bundles.

If the image to be evaluated is specified by Image ID or Image Digest then the `--tag` parameter must be added.
Policies are mapped to images based on registry/repo:tag so since an Image ID may may to multiple different _names_ we must specify the name user in the evaluation.

For example

    $ anchore-cli evaluate check d95f2513bdd2d94fd0c85ffd49cd024c0dda0fcd2862498f94e9553470fd08c2 --tag=docker.io/library/cassandra:latest



