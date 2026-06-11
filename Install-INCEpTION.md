The windows section is going to consist of guesses, unless Beata decides to share.

## General
https://inception-project.github.io/releases/40.6/docs/user-guide.html#sect_installation

We're (re)starting at version **40.6**.

### Downloads
https://inception-project.github.io/downloads/ -- with basic instructions. 

### Prerequisites
Note that this version assumes that you have at least Java 11. (In an updated system, that should not be a big issue -- my ancient Linux system has `openjdk 17.0.9 2023-10-17` on it, the [Adoptium](https://adoptium.net/) site has Java 25 prepared for download; Java 11 is also there, should one wish to get exactly that one.)


## Windows
### Java

Adoptium link (that should switch to the Windoze section automagically if you access the main page, but): https://adoptium.net/temurin/releases , you may want to choose the .msi installer for JDK.

There is also a way to install stuff via [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/), which is probably there in your newest Windows. The relevant command for Java 25 is: `winget install EclipseAdoptium.Temurin.25.JDK`

### Install
Download the jar file (link above) and run it by double-clicking -- it will hopefully start, or we have a problem.


## Linux
### Java
What I could do is `apt-get install temurin-25-jdk`, but I'm going to stay with Java 17 for now, since:

```
$ sudo update-alternatives --list java
/usr/lib/jvm/java-11-openjdk-amd64/bin/java
/usr/lib/jvm/java-17-openjdk-amd64/bin/java
/usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java
```
### Start it
```
$ java -jar inception-app-webapp-40.6-standalone.jar 
Error: LinkageError occurred while loading main class de.tudarmstadt.ukp.inception.bootloader.ExtensibleClasspathEnabledWarLauncher
        java.lang.UnsupportedClassVersionError: de/tudarmstadt/ukp/inception/bootloader/ExtensibleClasspathEnabledWarLauncher has been compiled by a more recent version of the Java Runtime (class file version 65.0), this version of the Java Runtime only recognizes class file versions up to 61.0
```
... which means that I do need that new Java, or a recompilation of the old one. So the new one it is.