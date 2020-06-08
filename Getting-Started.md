## LabRAD Manager

The LabRAD Manager facilitates communication between servers (typically a wrapper for some device) and clients (typically a GUI or experimental script). Only one LabRAD Manager needs to run per experiment, but multiple managers can be run on multiple computers if desired (clients can choose which manager to register with on startup). When a server file is executed, it registers with the manager, allowing the manager access to all of the functions it contains. Clients, also register with the manager, giving them access to all server functions (on all running servers) that are registered. If you already have a lab with a running manager, you only need to install the Python API, pylabrad, allowing you to use Python to communicate with the manager. If that is the case proceed to the [pylabrad](#pylabrad) section.

### LabRAD Manager installation

This guide explains how to install the LabRad Manager on a Windows 10 operating system as of 6/7/2020. First, every computer should contain a folder named "Code" in the home directory of the computer you're installing LabRAD on. If you don't have one, create it. The latest version of the manager is written in Scala, and binary distributions are kept on [bintray](https://bintray.com/labrad/generic/scalabrad#files). Download the most recent version (0.8.3 in this example) and extract the files to the "Code" folder.

Next you'll need to [download](https://www.java.com/en/download/manual.jsp) and install Java 8 (64-bit). After installation you MUST restart your computer. 


## pylabrad

Instructions for some other operating systems may be found [here](https://github.com/Hambush/hambush/wiki/Installation-instructions), but the information may be out of date.

