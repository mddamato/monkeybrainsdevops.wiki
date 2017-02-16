### Install an alternative terminal for Windows
This is solely up to your preference. You may have better options if your machine comes with Windows 10. If not, one recommendation we have is [Cmder](http://cmder.net). The "full" version of it provides support for a variety of Unix commands. Otherwise, use the mini version.

### Install Chocolatey (Needs testing)
[Chocolatey](https://chocolatey.org) is a relatively new package manager for Windows

    * Install using Powershell
    iwr https://chocolatey.org/install.ps1 -UseBasicParsing | iex

### Install and set up Git
You'll need Git to clone example projects for use through the tutorials, as well as to push your own code in later lessons.

Install Git from their [official site](https://git-scm.com/downloads)

After installation, create a Github account if you don't already have one. Afterwards, set up SSH keys using Github's handy dandy [SSH guide](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/), making sure that you're following the correct instructions for your platform. Finally, verify that your keys were set up correctly by connectivity to Github using [Github's testing guide](https://help.github.com/articles/testing-your-ssh-connection/). 

Now that you have access to `git`, try cloning this project as well

    git clone git@github.com:mongoos2006/monkeybrainsdevops.git

### Install Java
Install from Oracle [directly](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

You can verify that the JDK version has been installed (as opposed to the JRE) by running `javac -version`.

### Install Gradle
Install via Gradle's official [instructions](https://gradle.org/install#manually).

### Install Docker
If you are on Windows 10, docker 1.12.6 is mirrored [here](https://fs.rezie.uk/utils/win/docker/1.12.6.9655/InstallDocker.msi).
Otherwise, you can either request access to an EC2 instance, or use Docker via a Linux VM (e.g. with Virtualbox)

Note: When setting up in Unix environments, you can optionally allow `docker` to be used from a non-root user. Follow the steps [here](https://docs.docker.com/engine/installation/linux/linux-postinstall/#/manage-docker-as-a-non-root-user)

## Setting up insecure registries
If you plan on connecting to insecure registries (i.e. not over HTTPS), open up the Preferences panel after installing Docker by clicking on the whale icon in the System Tray icons area and then `Settings` In the `Daemon` tab, switch to the `Advanced` toggle option and then supply your registry's hostname as the value into the `insecure-registries` key. Note that the value is part of an array, so your hostname should be in double quotes. Then select `Apply` and once Docker restarts, test your configuration by attempting to log in to the registry

    oc login -u username -p password -e doesntmatter registry_url

### IDEs and Text Editors
This is purely up to your preference. The more common choices for full fledged IDEs are usually [Eclipse](http://www.eclipse.org/downloads/) or [IntelliJ](https://www.jetbrains.com/idea/download/). For text editors, [Visual Studio Code](https://code.visualstudio.com) and [Atom](https://atom.io) are good cross platform choices. Also consider [Notepad++](https://notepad-plus-plus.org/download/) which is a very useful and lightweight editor.

### Download Openshift CLI tools
Download the latest stable Windows version from the [releases page](https://github.com/openshift/origin/releases) and extract to a location of your choice. Optionally, include this in your PATH.