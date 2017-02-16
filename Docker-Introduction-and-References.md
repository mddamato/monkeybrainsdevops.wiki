### Docker Background and Introduction

These are all recommended reading for those that are new to Docker (or if you wanted to brush up on the subject). Certain aspects of Docker that deserve extra attention, such as volumes/storage, may have their own articles below.

You can ignore the Fig portions: https://www.codementor.io/docker/tutorial/what-is-docker-tutorial-andrew-baker-oreilly

Another good primer: https://medium.freecodecamp.com/a-beginner-friendly-introduction-to-containers-vms-and-docker-79a9e3e119b#.w27msacgp

Docker storage introduction: https://deis.com/blog/2016/docker-storage-introduction/

Docker configuration: https://docs.docker.com/engine/admin/
* Docker's official documentation for configuring the daemon has seen a melange of methods and changes that may or may not be simple to follow (e.g. for Centos/RHEL). If you run into issues, raise an issue or try searching for (recent) documentation for your desired distribution.

***

### One-stop-shop Reference Guides

These are links to reference documentation for Docker, usually from Docker's official site. Be mindful of the version numbers of the documentation, as features can come and go rather easily in the Docker world.

Dockerfiles: https://docs.docker.com/engine/reference/builder/

CLI: https://docs.docker.com/v1.12/engine/reference/commandline/

Building images: https://docs.docker.com/v1.12/engine/reference/builder/

Running images: https://docs.docker.com/v1.12/engine/reference/run/

**When in doubt, pass in** `--help` **to your docker command to view its help page (such as for the available options for that command). For in-depth information, check out the above links.**

***

### Command Workflows

**(Very) Basic Usage**

This provides you with the most basic of basics workflow in using Docker. No optional parameters are supplied to the commands used in this scenario.

1. At its most basic, you can build images from your applications by running `docker build .` This specific command assumes that you have a Dockerfile in the current directory. 
2. Once your image has been built successfully, you can verify this through `docker images`.
3. Then to run your image, you can use `docker run image_name` to create a container of your image and start it. And to stop the image, hit `Ctrl+C`.
4. Finally, you can delete your image once you are done with it by running `docker rmi image_name`.


**Fun with options**

While the option-less scenario above is simply, it is also probably impractical and not what you will want to stick with. The scenario below uses all of the commands from above, but also supplying extra options to modify the default behaviors. 

1. You can build images while supplying the `-t` flag, which allows you to tag your image (by default, your images will be tagged with `latest`). If you have a specific version number in mind, say v0.0.1, you can use `docker build -t v0.0.1 .`
2. Once you have been making images for some time, you may want to be able to better filter the output of `docker images`. One reason may be that you want a list of your images created since a particular version, which is accomplished through `docker images -f "since=image_name:v0.0.4` This is particularly helpful if you've been creating different images (and not just by their tag value).
3. By default, docker runs your container in the foreground, allowing you access to it immediately. You can have it run in the background instead if that is not necessary through `docker run -d image_name`. You can verify that it is running through `docker ps`. And once you do not need it anymore, you can stop it through `docker stop image_name`.
4. Sometimes, you may need to force your images to be deleted (e.g. it is being depended upon by another image). Assuming that you are fine to go ahead with the deletion, this can then be accomplished using `docker rmi -f image_name`

***

### Other considerations

**Trivia - Image discovery**

The official [Docker Hub](https://hub.docker.com) site provides a trove of publicly accessible images that you can download, as well as documentation to go along with them. You can have similar functionality in CLI-land, but it can become more complicated. The basic syntax to search for images is

    docker search image_name 

This returns a list of matching images, which can also include third-party (non-official) ones as well; the official image is marked as such with the `[OK]` label in the `OFFICIAL` column. Note that images with multiple tags are not displayed, nor is there a flag available to search by tags. Instead, the only available CLI method dealing with tag searching is

    docker search image_name:tag_name

which isn't particularly helpful. The simplest way around this is to use the image's Docker Hub page. Workarounds using the CLI is available. One particular method uses the `curl` command on the image's tags URL to retrieve a JSON list of all available tags. Because the list isn't formatted, you may then likely want to use a JSON parser such as [jq](https://stedolan.github.io/jq/) to aid with legibility

    curl https://registry.hub.docker.com/v2/repositories/library/rabbitmq/tags/ | jq

`jq` has various [options available](https://stedolan.github.io/jq/tutorial/) to further improve the resulting output. For example, it is likely the case that you would like to only know the tag names

    curl https://registry.hub.docker.com/v2/repositories/library/rabbitmq/tags/ | jq ".results[].name"

This would yield a list of all the "name" attributes from the image, in this case, RabbitMQ. Note that even with this method you must know the tags URL. However, this may be useful if you have a need to retrieve your image's tags via a script, such as when performed in a Jenkins job.

**Dockerfiles**

In order to create images, a corresponding Dockerfile is needed for use in the build process. Generally, Dockerfiles start off with some starting image (e.g. some Unix distro) which provides your application with a base filesystem to work from. Afterwards, each additional statement in the Dockerfile commits changes to that base until it is ready for an application to run on. For this reason, Dockerfiles can be very as complicated as the application requires. Docker Hub is a good place to check out examples of the various Dockerfiles that many common images use, such as [Postgres](https://github.com/docker-library/postgres/blob/5159417968c6a08e2ed784498cba28f22a74b03e/9.6/Dockerfile) and [RabbitMQ](https://github.com/docker-library/rabbitmq/blob/366975d8089b28fb2a58054835f80e1a74328d05/debian/Dockerfile) - these are very good references of Dockerfiles that use a wide variety of commands along with a more complex build process.

**Docker Volumes**

Docker by default stores data within the container that an image runs on. Any filesystem changes, such as logs generated from applications, are therefore ephemeral and exist only for the life of the container. There are a few ways to provide persistence for different situations. 

One method, similar to how images are built, is through the `docker commit` command, which will add any new changes in the image as a new layer. This can be useful for debugging, but it would ultimately be a better practice to update (or create) the image's Dockerfile instead. However, this strategy would be impractical as a means to persist application data.

Instead, Docker has the concept of volumes which when used will create (by default) a directory on the machine machine that is mapped into the container's filesystem; depending on the operating system, this location can be different - e.g. `/var/lib/docker` for Linux. Because the directory on the host is not removed when the container is, containers that are destroyed and recreated can continue to access the contents of that directory as long as it is mapped appropriately (e.g. using the `VOLUME` Dockerfile statement, or the `-v` flag via `docker run`) To view a list of volumes that currently exist, use `docker volume ls` Then the `docker volume inspect volume_name` can be used to further view details about a specific volume, such as its location.

***

### Application Examples

**Example: Running RabbitMQ**

[RabbitMQ](https://www.rabbitmq.com) ([Docker Hub page](https://hub.docker.com/_/rabbitmq/)) is a messaging queue based on the [AMQP protocol](https://www.rabbitmq.com/tutorials/amqp-concepts.html) which can be quickly deployed with Docker. The following steps introduce new commands and/or options with some explanations. Make sure to check out the reference docs above if you want to know more about them.

1. Pull the image from Dockerhub

    ```
    docker pull rabbitmq:3-management
    ```
    By default, `docker pull` will retrieve images from docker.io. This can be modified by changing your daemon configuration, such as if you need to retrieve images from private repositories.

2. Create and start a container

    ```
    docker run -d --hostname my-rabbit --name some-rabbit -p 8080:15672 rabbitmq:3-management
    * This command is taken from the RabbitMQ's Dockerhub page
    ```
    This command is the more common way of using `docker run`. A brief description on what it is doing:
    1. As aforementioned, the `-d` option causes the container to run in the background, freeing up your terminal
    2. The `--hostname` flag sets the container's hostname. This isn't usually required, but will come into play with more advanced usage of Docker
    3. The `--name` flag sets the name of the container. By default Docker will name your containers using random English words in the format `{word1}_{word2}`. This is useful for when you are trying to reference your containers (e.g. for logs or deletion), and would prefer to a set name
    4. The `-p` flag maps a port on your localhost to the container's port using the format `host_port:container_port`. In this case, RabbitMQ exposes its management console on the 15672 port, and you can specify any valid host port as desired. If this flag is not provided, then you can only access the console page if you are executing commands directly within the container, e.g. by using `docker exec`
    5. The last parameter is the name of the RabbitMQ image and its tag name. Note that if you did not attempt a pull in the previous step, `docker run` will also do that for you if the Docker daemon does not find the image locally

3. Access the management console by pointing your browser to `localhost:8080` If the container started up correctly, you should be able to see the RabbitMQ management page and log in using the username/password pair guest/guest

4. Stop and remove the container

    ```
    docker kill rabbitmq
    * This is a utility command that combines the functionalities of docker stop and docker rm
    * Assumes that you named your container rabbitmq
    ```