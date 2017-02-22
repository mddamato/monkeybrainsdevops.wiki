### Jenkins Background and Introduction

At the heart of any sort of [continuous integration](https://www.martinfowler.com/articles/continuousIntegration.html) and [continuous delivery](https://martinfowler.com/bliki/ContinuousDelivery.html) implementation you will usually find Jenkins which serves as the puppetmaster. 

The numerous examples in this repo provides ways using maven and gradle to build and docker-ize the applications. Through Jenkins, the builds can be easily automated through various means - using GitHub triggers, Jenkins can detect when a new change to a particular repository has received a new code change, and build the application to however the specifications (Jenkinsfile) are defined.

### Reference Guides and Resources

Jenkinsfile basics https://jenkins.io/doc/book/pipeline/jenkinsfile/

### Notable Plugins

### Example Workflows