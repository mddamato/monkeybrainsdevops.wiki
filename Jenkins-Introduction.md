### Jenkins Background and Introduction

At the heart of any sort of [continuous integration](https://www.martinfowler.com/articles/continuousIntegration.html) and [continuous delivery](https://martinfowler.com/bliki/ContinuousDelivery.html) implementation you will usually find Jenkins which serves as the puppetmaster. 

The numerous examples in this repo provides ways using maven and gradle to build and docker-ize the applications. Through Jenkins, the builds can be easily automated through various means - using GitHub triggers, Jenkins can detect when a new change to a particular repository has received a new code change, and build the application to however the specifications (Jenkinsfile) are defined.

* Note: This doc assumes usage of Jenkins' [pipeline-as-code](https://jenkins.io/doc/book/pipeline-as-code/) features (i.e. Jenkins 2.0)

### Reference Guides and Resources

Jenkinsfile basics https://jenkins.io/doc/book/pipeline/jenkinsfile/

### Notable Plugins

[Credentials Binding Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Credentials+Binding+Plugin)
Jenkins jobs oftentimes require the usage of credentials to access remote services, such as a Docker repository. While Jenkins provides a storage solution for credentials, you may need to reference them from within a shell script. This plugin provides a way to reference these credentials via environment variables (and has a bonus of automatically masking them, should they be printed).

### Example Workflows