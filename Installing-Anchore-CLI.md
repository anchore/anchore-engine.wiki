# Overview

The Anchore CLI is published as a Python Package that can be installed form source from the Python [PyPI](https://pypi.python.org/pypi) package repository.


## Installing Anchore CLI on CentOS and Red Hat Enterprise Linux

    yum install -y epel-release
    yum install -y python-pip
    pip install anchore-cli

## Installing Anchore CLI on Debian and Ubuntu

    apt-get update 
    apt-get install python-pip
    pip install anchore-cli 

## Installing the ANCHORE CLI from source

    git clone https://github.com/anchore/anchore-cli
    cd anchore-cli
    pip install --user --upgrade . 
