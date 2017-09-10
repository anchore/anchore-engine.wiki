# Overview

Policy Bundle
The Anchore Engine reads policies stored in a _Policy Bundle_ that contain:
* Policies
* Whitelists
* Mappings

The Anchore Engine can store multiple policy bundles but only one bundle can be active at any point in time.
It is common to store historic bundles to allow previous policies and evaluations to be inspected.

## Policies

A policy is made up from a set of rules that are used to perform an evaluation a container image. These rules can include checks on security vulnerabilities, package whitelists, blacklists, configuration file contents, presence of credentials in image, manifest changes, exposed ports or any user defined checks. These policies can applied globally or customized for specific images or categories of applications.

A policy can return one of two results:
* Pass: indicating that image complies with your policy
* Fail: indicating that the image is out of compliance with your policy.

An image that passes your policy may still produce warnings that you may wish to check.

### Rules
A policy is comprised of one or more rules, which are also called _gates_.
Each rule is configured with a check to perform, for example ‘check if blacklisted package openssh-server present’. The author or the policy defines the action to take based on that result.

## Mapping

The Policy Mapping defines which policies and whitelists should be used to perform the policy evaluation based on the registry, repository name and tag of a given image.
Using Policy Mapping you can set up multiple different policies that will be used on different images based on use case.
For example the policy applied to a web facing service may have different security and operational best practices rules than a database backend service.

# Creating Policies.

The Anchore Engine includes a default policy that performs basic CVE checks. More advanced policies can be created using the [Anchore Navigator](https://anchore.io).
Anchore Navigator is a service that provides image discovery, analysis and basic notifications for free. A paid tier opens up other features such as a support for private repositories and more advanced notifications.

The Policy Editor is currently a paid feature of the Navigator however the policy editor will be added to the free tier in October. Until then a free trial can be started, without requiring a credit card, which will open up the paid features such as the policy editor for 30 days until, by which time the Policy Editor will be opened up for use for the free tier.

Help for the Policy Editor can be found in the [online documentation](https://anchore.com/docs/).

# Managing Policies

Policies can be managed using the REST API or the `anchore-cli policy` command.

## Adding Policies from CLI

The `anchore-cli` tool allows you to upload policy bundles to the Anchore Engine.
Policy bundles can be created manually or downloaded from the Anchore Navigator. See: [Policy Editor](https://anchore.com/docs/policies/)

    anchore-cli policy add /path/to/policy/bundle.json

**Note:** Adding a policy bundle will automatically set the bundle to be active.

## Adding Policies from the Anchore Navigator

The Anchore Engine can be configured to automatically download policy bundles from the Anchore Navigator. Once configured any changes made to policies, whitelists or mappings will be synchronized to the Anchore Engine.

To enable automatic policy synchronization refer to the [installation page](https://github.com/anchore/anchore-engine/wiki/Installation) - configuration section 3.
By default policy bundled will be synchronized every 5 minutes. The update frequency can be configured in the Anchore Engine configuration file `config.yaml` by changing the `services.catalog.cycle_times.policy_bundle_sync.` option.

## Listing Policies

The Anchore Engine may store multiple policy bundles however at a given time only one bundle may be active.
Policy bundles can be listed using the `policy list command`.

    $ anchore-cli policy list
    Policy ID                                   Active        Created                    Updated                    

    715a6056-87ab-49fb-abef-f4b4198c67bf        True          2017-09-02T12:33:28        2017-09-02T12:33:28        

    2170857d-b660-4b56-a1a7-06550bf02eb2        False         2017-09-02T12:33:14        2017-09-02T12:33:28   
    

Each policy has a unique ID that will be reference in policy evaluation reports.

**Note:** Times are reported in UTC.


## Viewing Policies

Using the `policy get` command, summary or detailed information about a policy can be retrieved.
The policy is referenced using its unique id.

    $ policy get 715a6056-87ab-49fb-abef-f4b4198c67bf

    Policy ID: 715a6056-87ab-49fb-abef-f4b4198c67bf
    Active: True
    Created: 2017-09-03T12:33:28
    Updated: 2017-09-03T12:33:28

The policy bundle can be downloaded in JSON format by passing the `--detail` parameter.

 $ anchore-cli policy get 715a6056-87ab-49fb-abef-f4b4198c67bf --detail > policybundle.json

## Activating Policies

The `policy activate` command can be used to activate a policy bundle.
The policy bundle is referenced using its unique id which can be retrieved using the `policy list` command.

    $ anchore-cli policy activate 2170857d-b660-4b56-a1a7-06550bf02eb2

**Note:** If the Anchore Engine has been configured to automatically synchronize policy bundles from the Anchore Navigator then the active policy may be overridden automatically during the next sync.

## Deleting Policies

Policies can be deleted from the Anchore Engine using the `policy del` command
The policy is referenced using its unique id.
A policy marked as _active_ cannot be deleted, another policy has to be marked active before deleting the currently active policy.

    $ anchore-cli policy del 715a6056-87ab-49fb-abef-f4b4198c67bf


## Next steps

Now that the Anchore Engine is installed and running head over to [Getting Started](https://github.com/anchore/anchore-engine/wiki/Getting-Started)
