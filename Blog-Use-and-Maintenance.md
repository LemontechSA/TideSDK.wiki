## Overview

The TideSDK blog is conveniently hosted on git using the awesome Octopress. This allows developers and contributors with access to the blog on git to post about their developments. It also keeps everything at the simplest level writing in markdown and committing posts just as they would any other work. 

## Getting Prerequisites Installed

Getting the prerequisites for the blog on your system is the most difficult aspect of working with the blog. Once you have what you need, posting is a snap. All will go well if you follow the following for your platform:

### OSX Snow Leopard (10.6.8)



### OSX Lion (10.7.3)

The default compiler for OSX changed in lion to gcc llvm. This has caused issues with several builds of software. Octopress builds easily with the gcc toolchain, so we will install that first. Just run the package install available on link below:

[GCC-10.7-v2.pkg](https://github.com/kennethreitz/osx-gcc-installer/downloads)

On Lion, /usr/bin/gcc is linked to /usr/bin/llvm-gcc-4.2. To build we need to ensure the right compiler is used. To do this:



### Windows

On windows yari can be used as opposed to RVM for multiple versions of Ruby
```
git clone git://github.com/scottmuc/yari.git yari
```
Once complete, setup the required Ruby environment:
```
yari 1.9.2
```

## Checking out the Blog


## Modifying the Configuration

Configuration settings for the blog are contained in the _config.yml file. Please do not make changes in this configuration without consultation. Once the changes have been made, commit them to git and push changes.

```
git commit -m 'your commit message'
git push
```
Then run the following commands:

```
rake generate
rake deploy
```
## Creating a Post


## Viewing the Blog Locally


## Upgrading Octopress