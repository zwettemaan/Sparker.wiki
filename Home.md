# Rationale

## Basic principles:

- For newbies: carefully hide the complex, uninteresting details. A newbie must be able to download a Sparker and be up and running in 15 minutes.
- For pros: make it easy to inspect the uninteresting details. A pro must be able to dig in and see what's going on behind the screens. Everything is easily exposed; nothing is hidden.
- Minimal dependencies on other software: no need to install additional stuff. Download the Sparker, and get going.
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


