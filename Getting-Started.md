If you have not yet installed and started the Anchore Engine please [Start Here](Installation).

# Accessing the Anchore Engine

The Anchore engine exposes two RESTful web service: 
- API Service : The public interface to the Anchore Engine providing APIs to allow management and inspection of images, policies, subscriptions and registries.
- Kubernetes WebHook : An optional service exposing the Kubernetes [Image Policy WebHook](https://kubernetes.io/docs/admin/admission-controllers/#imagepolicywebhook) API.

While the Anchore Engine can be accessed directly through the REST API the simplest way to interact with the Anchore Engine is using the [Anchore CLI](https://github.com/anchore/anchore-cli).

## Installing Anchore CLI

The Anchore CLI is published on the Python [PyPI](https://pypi.python.org/pypi) package repository.

## Installing Anchore CLI on CentOS and Red Hat Enterprise Linux

    yum install -y epel-release
    yum install -y python-pip
    pip install anchore-cli

## Installing Anchore CLI on Debian and Ubuntu

    apt-get update 
    apt-get install python-pip
    pip install anchore-cli 

