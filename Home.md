# Rationale

## Basic principles:

- For newbies: carefully hide the complex, uninteresting details. A newbie must be able to download a Sparker and be up and running in 15 minutes.
- For pros: make it easy to inspect the uninteresting details. A pro must be able to dig in and see what's going on behind the screens. Everything is easily exposed; nothing is hidden.
- Minimal dependencies on other software: no need to install additional stuff. Download the Sparker, and get going.
- For newbies: easy to start over. When you're getting started, you will often make a few wrong turns, and at some point, you want to clear the slate and start over. Sparker makes that easy. You can remove any and all tentacles it has inserted into your computer and start over.
- Customizable; anything you don't like, you can change
- Open source
- Cross-platform Windows/Mac
- All 'internals' are written as command-line scripts that are easy to read and study. 
- Use whatever IDE (Integrated Development Environment) you prefer.
- No need to type commands on a command line. Apart from a few exceptions, the command-line scripts can all be double-clicked in the Finder or Explorer to make them run. 
- There are multiple Sparkers, one per major area. Currently I have JSXSparker and CEPSparker. UXPSparker is on the cards. Other Sparkers are possible - the Sparker application is quite generic.

## Hide the uninteresting details

The Sparker project started out of a sense of frustration. 

The development environments and platforms I do system development on are very diverse. From COBOL to Prolog to C++ to Python - that kind of stuff. But a large chunk of my work involves the Adobe Creative Cloud apps. 

Developing for these apps involves a hodgepodge of development environments: JavaScript/node.js/ExtendScript/C++/HTML/CSS/CEP/UXP...

The Adobe Creative Cloud apps are heterogenous. From 10,000 feet up, they seem to offer a consistent approach to automation and they share a lot of common traits. But that apparent consistency is nothing more than a thin veneer. When it comes to the details, the consistency between the Creative Cloud apps all but vanishes.

As a result, for a newbie to get started with automating Adobe Creative Cloud apps is difficult. 

Before even getting your feet wet with trivial scripts, you need to figure out how to get such trivial script to run, and that is _not_ trivial.

Simply writing a 'hello world' and getting it to run is a major quagmire.

What I want a Sparker system to do is hide all the gory details, like: 
- where to install a script
- how to configure the debugger
- how to run a script in a particular Adobe Creative Cloud app
...

A newbie to scripting should be able to get a 'Hello World' script up and running in minutes.

## Everything is Exposed

Over time, I've seen many 'wizards'. These are tools or IDEs that attempt to hide the gory details. That might be fun initially, but once things start to get 'real' those wizards become a hindrance. 

They stop you from fully understanding what is going on, and can make simple things seem complex.

For Sparker, I want to avoid that. 

A Sparker system is essentially a trio of (templates + Sparker app + helper scripts). 

The Sparker app takes the templates and converts them into a usable script source code structure. 

The helper scripts take care of installing, building, removing, navigating... 

For any particular project, you'd run the Sparker app once, and after that you'll be double-clicking many of the helper scripts over and over.

The Sparker app itself is written in Xojo, and provided in the individual Sparker projects a compiled executable (.app or .exe). 

The Sparker app has very little magic: it is essentially a search-and-replace tool which looks for template source code and which replaces placeholders with selected values. It has some very limited preprocessor capabilities vaguely modelled on the C/C++ preprocessor.

For example, the starter code might contain some source code which refers to a string `"$$TARGET_APP$$"`. The Sparker app will find that and replace it with the actual application picked by the user (e.g. the string might become `"InDesign"`).

Apart from Sparker, everything else is spelled out in command-line scripts. You can open any of these scripts in a text editor and find out exactly what they do. I've made great efforts to make them readable.

## Minimal Dependency on Other Software

Consider the scenario where you Google around, you find a library or tool that would work for you. And then you find out you need to install version XYZ of tool PQR which in turns needs C++ compiler bladibla and you end up in install hell.

I wanted to avoid that with Sparker. When you use one of the Sparker projects, you can download the ZIP file from Github, and get going. Nothing else to install.

That is not completely true - if you want to debug, you will need to install Visual Studio Code and the Adobe ExtendScript Debugger plugin or ExtendScript Toolkit. But these are optional. To simply run a script, no extra downloads are needed.

Also, you need to have a good text editor. In a pinch, even Notepad would do, but to be realistic, you need some proper text editor: Sublime Text, Notepad++, BBEdit, Atom, Visual Studio Code, UltraEdit... any of them is fine. Do not use Microsoft Word or any word processor (e.g. avoid Apple TextEdit). You need a proper text editor, not a word processor.

## Easy to Start Over

It all depends on how you approach development, but personally, I like to 'clear the slate'.

When I am getting my feet wet with a new environment, I like to muck around, and eventually, clear it all away and start over.

I found that a lot of existing 'wizardry' environments do wizardry stuff, and invariably they don't really 'clear the slate'. They only clear 'most of the slate' and little bits and pieces remain stuck in your system here and there.

With Sparker you should be able to fully clear the slate. No files left behind.

## Customizable

The template used by a Sparker project is fully customizable. If you have a favorite template to start with, you can templatize it and make it part of the Sparker project.

You can introduce your own placeholders and so on...

The Sparker app currently drives both CEPSparker and JSXSparker which include very different templates, but the same app is used to process their templates.

## Open Source

It's all open source, under an MIT license. 

JSXSparker and CEPSparker are both fully open source under an MIT license.

The Sparker app is the least 'open' component, in that I've used Xojo as the development environment, and unless you have a license for Xojo, you won't be able to recompile the app. But the source code to Sparker is fully open.

Also, as you would expect, my code signing certificates are not part of the open source: if you want to recompile and republish part of the Sparker software, you'll need to get your own code signing certificates.

## Cross-platform Win/Mac

The Sparker app is compiled for both platforms.

All command line scripts have been written twice: once as a Bash-script for Mac OS X, and once a a .bat script for Windows. On Windows, I also used a fair bit of PowerShell, which is a standard component of Windows.

## Easy to Inspect Command-Line Scripts

Simply open any of the command line scripts in a text editor.

All these script rely on a whole bunch of environment variables. Once you generate a new Sparker-based project from the template, you'll find a folder called 'BuildSettings'.

In this folder, you'll find a few .command/.bat files which set up a whole collection of environment variables that reflect the configuration options made in the Sparker user interface. 

Example `configSettings.command` for Mac OS X:
```
export TARGET_NAME="JSX Sparker"
export DESPACED_TARGET_NAME="JSXSparker"
export TARGET_DIRNAME="JSXSparker"
export TARGET_APP_SELECTED="Premiere Pro"
export TARGET_APP="Premiere Pro"
export TARGET_FILENAME_EXTENSION="jsx"
export TARGET_APP_CODE="PPRO"
export TARGET_APP_CPU_WORDSIZE="64"
export TARGET_APP_SCRIPT_DIR=~/"Documents/Adobe Scripts/Premiere Pro/"
export TARGET_CC_VERSION_SELECTED="Any"
export TARGET_CC_VERSION="2020"
export TARGET_PREMIERE_PRO_VERSION="14.0"
export TARGET_APP_VERSION="14.0"
export TARGET_CC_LANGUAGE_CODE="en_US"
export USE_PERSISTENT_ENGINE="OFF"
export SHORTCODE="JSPK"
export PHOTOSHOP_MENU="scripts"
export PHOTOSHOP_SCRIPT_GUID="03CC9D51-6AB0-42EE-AA54-7032A2712207"
export STARTERCODE="HelloWorld"
export ENABLE_LOG_ENTRY_EXIT="OFF"
export PREFS_FILENAME="JSXSparkerPreferences.json"
export TARGET_APP_CPU_WORD_SIZE="64"
export TARGET_APP_SPECIFIER="premierepro"
export TARGET_APP_VERSION="14.0"
export TARGET_APP_SPECIFIER_VERSION="14.0"
export APP_MAPPER_SCRIPT="function mapAppId(appId) {var retVal;switch (appId) {case \"KBRG\":retVal = \"Bridge\";break;case \"DRWV\":retVal = \"Dreamweaver\";break;case \"AICY\":retVal = \"InCopy\";break;case \"IDSN\":retVal = \"InDesign\";break;case \"ILST\":retVal = \"Illustrator\";break;case \"PHSH\":retVal = \"Photoshop\";break;case \"PPRO\":retVal = \"Premiere Pro\";break;}return retVal;}"
export TARGET_PREMIERE_PRO_SPECIFIER_VERSION="14.0"
export TARGET_APP_FULL_SPECIFIER="premierepro-14.0"
```
Example `configSettings.bat` for Windows:
```
SET TARGET_NAME=JSX Sparker
SET DESPACED_TARGET_NAME=JSXSparker
SET TARGET_DIRNAME=JSXSparker
SET TARGET_APP_SELECTED=Premiere Pro
SET TARGET_APP=Premiere Pro
SET TARGET_FILENAME_EXTENSION=jsx
SET TARGET_APP_CODE=PPRO
SET TARGET_APP_CPU_WORDSIZE=64
SET TARGET_APP_SCRIPT_DIR=%USERPROFILE%\Adobe Scripts\Premiere Pro\
SET TARGET_CC_VERSION_SELECTED=Any
SET TARGET_CC_VERSION=2020
SET TARGET_PREMIERE_PRO_VERSION=14.0
SET TARGET_APP_VERSION=14.0
SET TARGET_CC_LANGUAGE_CODE=en_US
SET USE_PERSISTENT_ENGINE=OFF
SET SHORTCODE=JSPK
SET PHOTOSHOP_MENU=scripts
SET PHOTOSHOP_SCRIPT_GUID=03CC9D51-6AB0-42EE-AA54-7032A2712207
SET STARTERCODE=HelloWorld
SET ENABLE_LOG_ENTRY_EXIT=OFF
SET PREFS_FILENAME=JSXSparkerPreferences.json
SET TARGET_APP_CPU_WORD_SIZE=64
SET TARGET_APP_SPECIFIER=premierepro
SET TARGET_APP_VERSION=14.0
SET TARGET_APP_SPECIFIER_VERSION=14.0
SET APP_MAPPER_SCRIPT=function mapAppId(appId) {var retVal;switch (appId) {case "KBRG":retVal = "Bridge";break;case "DRWV":retVal = "Dreamweaver";break;case "AICY":retVal = "InCopy";break;case "IDSN":retVal = "InDesign";break;case "ILST":retVal = "Illustrator";break;case "PHSH":retVal = "Photoshop";break;case "PPRO":retVal = "Premiere Pro";break;}return retVal;}
SET TARGET_PREMIERE_PRO_SPECIFIER_VERSION=14.0
SET TARGET_APP_FULL_SPECIFIER=premierepro-14.0
```
The command-line script rely heavily on these settings.