# Overview

## Policies

A policy is made up from a set of rules that are used to perform an evaluation a container image. These rules can include checks on security vulnerabilities, package whitelists, blacklists, configuration file contents, presence of credentials in image, manifest changes, exposed ports or any user defined checks. These policies can applied globally or customized for specific images or categories of applications.

A policy can return one of two results:
* Pass: indicating that image complies with your policy
* Fail: indicating that the image is out of compliance with your policy.

An image that passes your policy may still produce warnings that you may wish to check.

### Rules
A policy is comprised of one or more rules, which are also called _gates_.
Each rule is configured with a check to perform, for example ‘check if blacklisted package openssh-server present’. The author or the policy defines the action to take based on that result.

### Mapping

The Plicy bundThe Mapping Editor creates rules that define which policies and whitelists should be used to perform the policy evaluation of an image based on the registry, repository name and tag of a given image.
Using the Anchore Navigator organizations can set up multiple different policies that will be used on different images based on use case.
For example the policy applied to a web facing service may have different security and operational best practices rules than a database backend service.
Mappings are setup based on the Registry, Repository and Tag of an image.
Each field supports wildcards.

