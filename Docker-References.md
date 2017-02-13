**Docker Background and Introduction**

These are all recommended reading for those that are new to Docker (or if you wanted to brush up on the subject). Certain aspects of Docker that deserve extra attention, such as volumes/storage, may have their own articles below.

You can ignore the Fig portions: https://www.codementor.io/docker/tutorial/what-is-docker-tutorial-andrew-baker-oreilly

Another good primer: https://medium.freecodecamp.com/a-beginner-friendly-introduction-to-containers-vms-and-docker-79a9e3e119b#.w27msacgp

Docker storage introduction: https://deis.com/blog/2016/docker-storage-introduction/

***

**One-stop-shop Reference Guides**

On the CLI: https://docs.docker.com/v1.12/engine/reference/commandline/

On building images: https://docs.docker.com/v1.12/engine/reference/builder/

On running the images: https://docs.docker.com/v1.12/engine/reference/run/

**When in doubt, pass in** `--help` **to your docker command to view its help page (such as for the available options for that command). For in-depth information, check out the above links.**

***

**(Very) Basic Usage**

1. At its most basic, you can build images from your applications by running `docker build .` This specific command assumes that you have a Dockerfile in the current directory. 
2. Once your image has been built successfully, you can verify this through `docker images`.
3. Then to run your image, you can use `docker run image_name` to create a container of your image and start it. And to stop the image, hit `Ctrl+C`.
4. Finally, you can delete your image once you are done with it by running `docker rmi image_name`.

**Fun with options**

As mentioned earlier, there are usually various additional commands that you can supply to your commands. For example, as a variable of the above usage steps:

1. You can also build using the `-t` flag, which allows you to tag your image (by default, your images will be tagged with `latest`). If you have a specific version number in mind, say v0.0.1, you can use `docker build -t v0.0.1 .`
2. Once you have been making images for some time, you may want to be able to better filter the output of `docker images`. One reason may be that you want a list of your images created since a particular version, which is accomplished through `docker images -f "since=image_name:v0.0.4` This is particularly helpful if you've been creating different images (and not just by their tag value).
3. By default, docker runs your container in the foreground, allowing you access to it immediately. You can have it run in the background instead if that is not necessary through `docker run -d image_name`. You can verify that it is running through `docker ps`. And once you do not need it anymore, you can stop it through `docker stop image_name`.
4. Sometimes, you may need to force your images to be deleted (e.g. it is being depended upon by another image). Assuming that you are fine to go ahead with the deletion, this can then be accomplished using `docker rmi -f image_name`