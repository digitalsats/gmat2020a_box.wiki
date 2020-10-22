# Installation Guide
To simplify setting up the GMAT build environment, the Smallsats open source project is providing an Ubuntu virtual machine with the GMAT development environment preinstalled. This is packaged as a Vagrant virtual machine, [[#1.2.Vagrant Terminology|outline|box]], and accompanying bash scripts.

This write up is intended to guide those interested on installing the GMAT development virtual machine using Vagrant. It assumes nothing other than a fairly recent version of the [[#1.2.Vagrant Terminology|outline|host]] operating system, Linux, Windows or OSX is available.

If desired, you may also use an Ubuntu 18.04 native host and clone the Smallsats git repository into your home directory. In this case, you can skip to the s[[#6.4.Install GMAT Dependencies|outline|ection on installing GMAT dependencies]].

In the near future, OSX and Windows native development boxes will be made available.
## Assumptions
This document assumes that you know how to get to your home directory from the command line:

Windows systems:

* Command Prompt Window<br />
    cd \Users\[your user id]
* Powershell Window<br />
    cd ~

Linux and OSx systems Terminal window:<br />
    cd ~

It also assumes you know which directory your web browser will download files into, by default this is the Downloads directory under your home directory.

If you have changed your web browser's download directory, please make the appropriate changes to the instructions, below.