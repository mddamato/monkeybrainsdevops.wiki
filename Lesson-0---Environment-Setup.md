### Install Homebrew (MacOS only)
[Homebrew](http://brew.sh) is a very useful package manager for MacOS. We can use this to install most of the tools that we will be needing throughout the lessons. 

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Try to remember to keep Homebrew updated via `brew update`. If you have issues, `brew doctor` is usually a good first step.

### Install Chocolatey (Windows only)
[Chocolatey](https://chocolatey.org) is what Homebrew is for MacOS users, but for Windows

    * Install using Powershell
    iwr https://chocolatey.org/install.ps1 -UseBasicParsing | iex
    
### Install and set up Git
You'll need Git to clone example projects for use through the tutorials, as well as to push your own code in later lessons.

**MacOS**:

    brew install git
    * You may also be prompted to install xcode-select, which you can preemptively do via `xcode-select --install`.

**Windows**:
Install Git from their [official site](https://git-scm.com/downloads)

After installation, create a Github account if you don't already have one. Afterwards, set up SSH keys using Github's handy dandy [SSH guide](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/), making sure that you're following the correct instructions for your platform. Finally, verify that your keys were set up correctly by connectivity to Github using [Github's testing guide](https://help.github.com/articles/testing-your-ssh-connection/). 

Now that you have access to `git`, try cloning this project as well

    git clone git@github.com:mongoos2006/monkeybrainsdevops.git

### Install Java
**MacOS**: Use Homebrew to install Java from Oracle

    brew install java

**Windows**: Install from Oracle [directly](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

You can verify that the JDK version has been installed (as opposed to the JRE) by running `javac -version`. 

### Install Gradle
MacOS: Use Homebrew to install Gradle

    brew install gradle

Alternatively, you can also install it manually using Gradle's [instructions](https://gradle.org/install#manually).

Windows:
### Install Docker
TODO: Origin latest is currently compatible with Docker 1.12 - need to retrieve link for 1.12(.3), as the one from Docker is 1.13 and may introduce compatibility issues.

### IDEs and Text Editors
This is purely up to your preference. The more common choices for full fledged IDEs are usually [Eclipse](http://www.eclipse.org/downloads/) or [IntelliJ](https://www.jetbrains.com/idea/download/). For text editors, [Visual Studio Code](https://code.visualstudio.com) and [Atom](https://atom.io) are good cross platform choices. If you are on Windows, also consider [Notepad++](https://notepad-plus-plus.org/download/), and if you are on MacOS, try out [Sublime Text](https://www.sublimetext.com/3)