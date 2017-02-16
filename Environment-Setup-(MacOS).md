### Install Homebrew
[Homebrew](http://brew.sh) is a very useful package manager for MacOS. We can use this to install most of the tools that we will be needing throughout the lessons. 

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Try to remember to keep Homebrew updated via `brew update`. If you have issues, `brew doctor` is usually a good first step.
    
### Install and set up Git
You'll need Git to clone example projects for use through the tutorials, as well as to push your own code in later lessons.

    brew install git
    * You may also be prompted to install xcode-select, which you can preemptively do via `xcode-select --install`.


After installation, create a Github account if you don't already have one. Afterwards, set up SSH keys using Github's handy dandy [SSH guide](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/), making sure that you're following the correct instructions for your platform. Finally, verify that your keys were set up correctly by connectivity to Github using [Github's testing guide](https://help.github.com/articles/testing-your-ssh-connection/). 

Now that you have access to `git`, try cloning this project as well

    git clone git@github.com:mongoos2006/monkeybrainsdevops.git

### Install Java
Use Homebrew to install Java from Oracle

    brew install java

Alternatively, install from Oracle [directly](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

You can verify that the JDK version has been installed (as opposed to the JRE) by running `javac -version`. 

### Install Gradle
Use Homebrew to install Gradle

    brew install gradle

You can also install or check out other configurations via Gradle's official [instructions](https://gradle.org/install#manually).

### Install Docker
Docker for Mac v1.12.6 is mirrored [here](https://fs.rezie.uk/utils/mac/docker/1.12.6.14937/Docker.dmg).

Note: When setting up in Unix environments, you can optionally allow `docker` to be used from a non-root user. Follow the steps [here](https://docs.docker.com/engine/installation/linux/linux-postinstall/#/manage-docker-as-a-non-root-user)

## Setting up insecure registries
If you plan on connecting to insecure registries (i.e. not over HTTPS), open up the Preferences panel after installing Docker by clicking on the whale icon on the menu bar and then `Preferences...` In the `Advanced` tab, hit the `+` button and then input your registry's URL. Then select `Apply & Restart` and then after Docker restarts, test your configuration by attempting to log in to the registry

    oc login -u username -p password -e doesntmatter registry_url

### IDEs and Text Editors
This is purely up to your preference. The more common choices for full fledged IDEs are usually [Eclipse](http://www.eclipse.org/downloads/) or [IntelliJ](https://www.jetbrains.com/idea/download/). For text editors, [Visual Studio Code](https://code.visualstudio.com) and [Atom](https://atom.io) are good cross platform choices. You may also want to try out [Sublime Text](https://www.sublimetext.com/3), which is another lightweight editor.

### Download Openshift CLI tools
Download the latest stable MacOS version from the [releases page](https://github.com/openshift/origin/releases) and extract to a location of your choice. Optionally, include this in your PATH.