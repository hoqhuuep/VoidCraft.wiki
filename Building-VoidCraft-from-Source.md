## Development Tools

To build IslandCraft from source, it's recommended to have the following development tools installed:
* Git (I'm using "git version 1.9.4.msysgit.2")
* Gradle (I'm using "Gradle 2.11")
* Maven (I'm using "Apache Maven 3.2.1")
* JDK (I'm using "jdk1.8.0_73")

## Downloading the source

The recommended way to download the source is to check out the git repository. To do this you must have git installed. Then you can run the following command from a command prompt:

```
git clone https://github.com/hoqhuuep/VoidCraft.git
```

This will download the latest "develop" branch of VoidCraft. As this branch contains the latest development changes, it is not guaranteed to be stable. If you would like to build the latest stable version, run the following commands to switch to the "master" branch which only contains released versions:

```
cd VoidCraft
git checkout master
```

If you do not wish to use git, you can download the source ZIPs directly from github:

* [Development Branch (develop)](https://github.com/hoqhuuep/VoidCraft/archive/develop.zip)
* [Release Branch (master)](https://github.com/hoqhuuep/VoidCraft/archive/master.zip)

## Building VoidCraft using Gradle

If you do not wish to install Gradle, you can replace "gradle" with "gradlew" in the following command to use the wrapper scripts provided in the source. This command must be run from the root "VoidCraft" directory.

To build the Sponge plugin:

```
gradle sponge
```
