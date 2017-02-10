### 1. Install [Homebrew](http://brew.sh)
A helpful package manager for MacOS. We can use this to install most of the tools that we will be needing throughout the lessons. 

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Try to remember to keep Homebrew updated via `brew update`. If you have issues, `brew doctor` is usually a good first step.

### 2. Install Git
You'll need Git to clone example projects for use through the tutorials, as well as to push your own code in later lessons.

    brew install git

MacOS users: You may also be prompted to install xcode-select, which you can preemptively do via `xcode-select --install`

### 3. Install Java
Use Homebrew to install Java from Oracle

    brew install java

You can verify that the JDK version has been installed (as opposed to the JRE) by running `javac -version`. You can also install Java from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html) directly.

### 4. Install Gradle
Use Homebrew to install Gradle

    brew install gradle

Alternatively, you can also install it manually using Gradle's [instructions](https://gradle.org/install#manually).