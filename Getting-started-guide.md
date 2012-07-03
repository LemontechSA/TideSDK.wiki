## What is TideSDK?

Titanium is a rapid application development platform that utilises HTML, JavaScript, and CSS to develop quick and dynamic applications. In addition, the framework also has support for Python, Ruby and PHP with access to both the SDK framework and the DOM. Essentially, you can seamlessly create desktop web applications with you favourite back-end and front-end web technologies.

If you're familiar with developing client-side web applications for the web, you can transfer your skills to the desktop with relative ease. You may have heard of (or used) Adobe AIR, and there's no hiding that TideSDK is a similar product in a number of ways. The things that set it apart from Adobe's AIR include:

* TideSDK is released under the free/open source Apache license, for ultimate compatibility with your workflow, and infinite extensibility.
* Your existing skills in Python, Ruby, and PHP are immediately useful, without needing to learn Flash or Actionscript.
* Compile and publish your application for multiple platforms.
And much more!

## How it all works

A TideSDK application generally consists of:

 * HTML
 * CSS
 * JavaScript
 * optionally Python, Ruby, and PHP scripts
 * resources such as images, sound files, and any other resources your app requires

The application uses these resources in conjunction with a platform independent WebKit client and an extensive API.

Key features of the SDK include:

* Full filesystem access allows you to read and manage files.
* Internal SQLite database access makes storing local data a simple task.
* A network API allows you to interface with HTTP at a much lower level (including the ability to open socket connections to other services).
* Wrappers around Desktop features such as notifications, tray icons, and window menus so you can create more native applications for all major operating systems.

## What Do I Need To Get Started?

No special tools required to develop an TideSDK App. All you will need at minimum is:

* TideSDK
* Text editor

Optionally, you may use Titanium Developer or Titanium Studio developed by Appcelerator. We cannot guarantee compatibility with these in future as this software is not within our control. Please consult Appclerator's user documentation for more details.

## Getting the SDK


## Installing the SDK


## Creating an App


### Command Line

TBD

### Titanium Desktop

TBD

### Titanium Studio

TBD


## Verify your App by Running It

Once you've created your new project, you should verify that everything is working.

### Command Line

### Titanium Studio

### Titanium Developer

Opening the context menu (right-clicking or control-clicking) on the content area of your application should allow you to open up the WebKit web inspector. This is a quick way to experiment with the Titanium API.

## Application resources

Now, you're ready to start looking at code. Let's look at the files that Titanium Developer created. There are a number of files and important folders in your Desktop project:

* Resources - This folder is very important and contains all your application files such as your JavaScript, HTML, images, etc. This is the main folder you will use to include resources for your application. All files included in this folder are packaged and available to your application. Within your application you can use app:// URLs to refer to files within this folder. For instance, app://images/logo.png will refer to Resources/images/logo.png.
* tiapp.xml - This is the main application configuration file which contains details about your application and it's windows. It's recommend to only edit this file when Titanium Developer is not running. Refer to the tiapp.xml guide for more information on the tiapp.xml file.
* LICENSE.txt - This file describes the license that you application has. When a user first runs your application, they will see and have to agree to the contents of this file.
* manifest - This file describes some low-level details of your application, such as the version of the runtime that your application uses. Generally you will not need to edit this file and it should not be changed while Titanium Developer is running.
* dist - This directory is where Titanium Developer stages your application when you launch and package it. If you navigate into this directory, you can launch your application outside of Titanium Developer. As long as Titanium Developer is not running, it is safe to remove this directory.

## Configuring your application
Let's look at the files that Titanium Developer created. There are a number of files and important folders in your Desktop project:
Version - This describes the version of your application. It should be of the form major.minor[.micro]. The major and minor portions should be an integer between 1 and 256, while micro portion of the version is optional and should be an integer between 1 and 65536. It's important to follow this format so that application updates work properly for your users.
Description - This should just be a short description of your application.
Publisher - This will be your name or the name of your organization as appropriate.
Application Icon - The application icon will be used as the default icon for you application in several places including the application bundle icon on OS X, the Start Menu and Desktop icons on Windows and the window and dock icon. The path displayed in the box is relative to your application Resources directory. If you choose a path outside of your project, Titanium Developer will copy the file to your Resources directory.
Copyright - This line should be the copyright attribution line used for your application.
Language Modules - Activating a language module will cause that language to be available for use in script tags. Be aware that adding a language module may add overhead to runtime and distribution of your application.
Packaging and publishing your application
In the project perspective, click the Test &amp; Package button in the middle of the screen and then select the Package tab. You should see the following screen:
![packageproject](http://img.skitch.com/20100310-n996nf6s12p1hg771ymqy3jjx5.png "Packaging and publishing your application")
When packaging and publishing your application, it is sent to the Titanium packaging cloud and prepared for distribution on whatever platforms you wish. You have a few options when packaging:
Platforms - You can select any number of platforms for which to package your application. OS X applications are distributed as DMGs which contain an application bundle. Windows applications are distributed as MSI installer files. Linux applications are distributed as gzipped tar archives for either i386 or x86_64 installations.
Installer Type - You can either select your application to be network-installed or bundled. With network installs, when a user installs your application on a system without the Titanium runtime, it will be fetched via HTTP to their computer. A bundled application will be much large, but will include a copy of the Titanium runtime.
Publish Privacy - This determines whether or not the application will be visible to other people.
Release to Users - This setting controls whether or not users who are using your application will receive and automatic update notification when you publish your application.
Once you start the packaging process it may take several minutes for it to complete. when it finishes you'll be taken to the Links and given URLs to your freshly packaged application.

## Upgrading Your SDK