# Welcome to the Razorbotz NASA Robotic Mining Competition Project!
This page intends to provide a starting point and overview of the project, as well as a roadmap for how to get involved with the project even if you aren't familiar with the code or technology stack. 

## Overview
* Prerequisites
* Understanding the Codebase
* How to contribute

## Prerequisites
To begin the project, clone the repository to your local machine.

### Installing CMake
The project uses CMake to build the project.  If your machine does not have CMake already installed, download the latest version from the CMake website located [here](https://cmake.org/download/).  Follow the directions on the page to download and install the files.

### Installing ROS2
The project uses the Eloquent distribution of ROS2.  The installation guide is located [here](https://docs.ros.org/en/eloquent/Installation.html).  ROS2 can be built from source or from binary files.  After installing the files, follow the [tutorials](https://docs.ros.org/en/foxy/Tutorials.html) to better understand the distribution.

### Installing glib
Install the glibmm, gtkmm, and gdkmm libraries to build the control panel for the robot.

//TODO: Update information about building control panel via CMake.

//TODO: Add advice and tutorial/links to install via a Virtual Machine

//TODO: Update with instructions for using Docker to install everything once we have a Docker image built for it

## Understanding the Codebase
First things first: Don't be discouraged by the overall size of this project's package, most of the files/data are auto-generated build/CMake/log files. The code that we're concerned with is under the following directories:
* Root/C++ //Mainly for the Robot Controller Client. This code was written to interface between the robot and the computer controlling it.  It runs pure C++ code instead of spinning a ROS2 node.  This code was written to run on the client machine instead of on the robot, which is why the code is not in the ROS directory.
* ROS2/skinny/src //The majority of the code for the robot.

The ROS2/skinny directory contains folders for each of the packages that contain the ROS2 nodes for the project.

### Structure of the packages
ROS2 packages all contain the following:
* src folder //contains the source code / node files
* CMakeLists.txt //auto-generated file necessary for C++ ROS2 packages
* package.xml //auto-generated file necessary for C++ ROS2 packages

The src folder within a package contains the .cpp files that define nodes and supporting files for classes/objects/functions relevant to that package.