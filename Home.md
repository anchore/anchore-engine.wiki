The Anchore Engine is an open source project that provides a centralized service for inspection, analysis and certification of container images. The Anchore engine is provide as a Docker container image that can be run standalone or on an orchestration platform such as Kubernetes, Docker Swarm, Rancher or Amazon ECS.

The Anchore engine can be accessed directly through a RESTful API or via the Anchore [CLI](https://github.com/anchore/anchore-cli).  

Using the Anchore Engine, container images can be downloaded from Docker V2 compatible container registries, analyzed and evaluated against user defined policies. 

The Anchore Engine can be [integrated](https://github.com/anchore/anchore-engine/wiki/Jenkins-Integration) into CI/CD pipelines such as Jenkins to secure your CI/CD pipeline by adding image scanning including not just CVE based security scans but policy based scans that can include checks around security, compliance and operational best practices. 

The Anchore Engine can be integrated with Kuberenetes using the [image policy webhook](https://kubernetes.io/docs/admin/admission-controllers/#imagepolicywebhook) to ensure that only images that meet your policies will be run.

* Learn out to [install](https://github.com/anchore/anchore-engine/wiki/Installation) and configure Anchore Engine
* Read the [getting started guide](https://github.com/anchore/anchore-engine/wiki/Getting-Started) to learn basic commands and start analyzing your images

* [Working with Images](https://github.com/anchore/anchore-engine/wiki/Working-with-Images)
* Inspecting image [contents](https://github.com/anchore/anchore-engine/wiki/Inspecting-Image-Content) and [vulnerabilities](https://github.com/anchore/anchore-engine/wiki/Security-Vulnerability-Reporting).
* [Working with Policies](https://github.com/anchore/anchore-engine/wiki/Working-with-Policies)
* [Integrating with Jenkins] https://github.com/anchore/anchore-engine/wiki/Jenkins-Integration
* [Integrating with Kubernetes](https://github.com/anchore/anchore-engine/wiki/Kubernetes-Integration)

To get in touch with us for help or to contribute please go to the [Contact Anchore](https://github.com/anchore/anchore-engine/wiki/Contacting-Anchore) page or head over to [Slack](https://anchore.com/opensource/community/#slack)


