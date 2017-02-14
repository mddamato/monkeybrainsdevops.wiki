### Openshift/Kubernetes Background Introduction

For simple applications, running a few Docker containers is a relatively straightforward task. This becomes a challenge once the complexity of the application increases. If you require a strong level of availability in your application, how will you ensure this uptime? If traffic increases due to popularity, how do you handle scaling? What about continuous deployment strategies? These are some of the challenges that container PaaS offerings attempt to solve. Openshift is one example - it is (in the simplest terms), Kubernetes for the enterprise. While there are multiple flavors of Openshift available (e.g. Origin and Container Platform) we will focus on [Openshift Origin](https://github.com/openshift/origin), which is the upstream project.

Because Kubernetes plays such a vital role in Openshift, it is suggested that you give the Kubernetes Overview page a look (sections one through five): https://kubernetes.io/docs/tutorials/kubernetes-basics/
* Note that while not all Kubernetes concepts are used or congruent in Openshift land, the overview should provide most of the fundamental knowledge of how it powers Openshift

***

### Reference guides and helpful links

Origin official documentation https://docs.openshift.org/latest/welcome/index.html

Application creation https://docs.openshift.org/latest/dev_guide/application_lifecycle/new_app.html

Using images https://docs.openshift.org/latest/dev_guide/managing_images.html

***

### Workflows

* There are many different workflows that Openshift supports to deploy a given application and this reference doc will attempt to cover some of them.

**Docker image with private registry**

This method that we will primarily use will have you build a Docker image from an existing application, push it to a private registry, and have Openshift deploy that image. For brevity, authentication/accessibility steps are omitted; make sure that you have access to your private registry and the Openshift CLI

1. Build your image and tag it appropriately

    ```
    docker build -t registry/image_name:tag_name .
    ```

2. Push the image

    ```
    docker push registry/image_name:tag_name
    ```

3. Create a new Openshift project and the secrets for your registry

    ```
    oc new-project project_name
    oc secrets new-dockercfg secret_name --docker-username=username --docker-password=password --docker-email=doesnt_matter --docker-server=registry_url
    oc secrets link default secret_name --for=pull
    * The secret should be linked to the service account that your project deploys with, as it will use the credentials to initiate the docker pull process. By default the "default" service account will be used
    ```

4. Create an imagestream from your image

    ```
    oc import-image imagestream_name --from=image_name --confirm
    * The image_name refers to the same image name including the tag from the first step
    * Supply the --insecure flag if your Docker registry isn't configured to use https
    ```

5. Start a new deployment using the imagestream

    ```
    oc new-app -i imagestream_name
    ```

6. Wait a moment for your app to deploy. You can also check its status

    ```
    oc status -v
    ```
