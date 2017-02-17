### Introduction to Spring Boot

For those that are unfamiliar with Spring Boot, take a look at this brief [introduction post](http://www.adeveloperdiary.com/java/spring-boot/an-introduction-to-spring-boot/)

### Getting Started & Example Projects

An easy way to get started with creating a minimal Spring Boot project is to use the [generator](http://start.spring.io) that Spring provides. The tool accepts dependencies that may be needed, and then outputs a zip of a starter project with either a `pom` or `gradle` file with all the specified dependencies set up. After loading this into an IDE, wait for the dependencies to be retrieved.

Spring also provides a few example projects. A useful one may be the [Building a RESTful Web Service](http://spring.io/guides/gs/rest-service/) project which uses Spring Boot's REST controllers to build a simple web service. The guide covers the full process from checkout to running the application - making it useful for anyone unfamiliar Spring as well.

### Building Spring Projects with Docker

After becoming familiar with building a basic Spring project, the next step is to Docker-ize the application. Spring helpfully provides their [Spring Boot Docker guide](https://spring.io/guides/gs/spring-boot-docker/) to demonstrate this. Note that the guide briefly covers Dockerfiles. Therefore, it may be useful to go through the [[Docker introduction doc|Docker-Introduction-and-References]] first to get an understanding on Docker
* Important: It's safe to ignore the boot2docker references/instructions if Docker for Mac or Windows is already installed
* One of the instructions involves the docker push command, which the guide notes will fail unless the image is tagged properly. If a private registry has been set up, it is possible to use that, if desired

### Reference guides and links
* All guides below are for Spring Boot unless noted otherwise

All-in-one reference https://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/