# Abstract
Recently we have prepared PhASAR for being able to run in a [docker](https://www.docker.com) container. This makes it a lot easier to use PhASAR, since it is no longer required for each user to build it manually. Additionally PhASAR is now platform independent - as far as docker is, which increases the usability.

For more information about docker see the [documentation](https://docs.docker.com/get-started/) or [tutorial](https://www.docker.com/get-started).

In the following you can find guides on how to use PhASAR from a container and how to build it.

# Fetch a prebuilt Docker image
A prebuilt docker image can be found at [https://hub.docker.com/r/pdschbrt/phasar](https://hub.docker.com/r/pdschbrt/phasar).

Pull the docker image using:
```bash
docker pull pdschbrt/phasar
```
_We are currently setting up an automated pipeline such that a new docker image is build for each push made to PhASAR's repository._

# Build a Docker Image
When you don't want to use a prebuilt docker image, you can also build it yourself.

First, open the terminal and navigate to the top level PhASAR directory. This folder should contain a `Dockerfile` file. If not, please check your current branch. 
To build the image, type 
```bash
docker build -t phasar:latest .
```
This can take some time and will utilize as many cores of your machine as you have assigned to the docker engine.
Note: This build-process requires an internet connection as it needs to install all PhASAR-dependencies.
# Run PhASAR from a Container
Once you have installed docker and have a PhASAR-image available on your computer, running it is easy:
```bash
docker run phasar
```
Appending any command-line parameters will pass them directly to PhASAR. For example `docker run phasar --help` will display the help-screen of PhASAR.
