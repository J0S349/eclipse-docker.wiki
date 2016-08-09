# Eclipse IDE inside Docker container
![Docker Icon](https://lh6.googleusercontent.com/-jRgTzx8w4nE/AAAAAAAAAAI/AAAAAAAAAA0/SejL4V2EDuo/s0-c-k-no-ns/photo.jpg)

## Project Goal
The goal of this project was to create a virtual environment that is able to reduce any dependency issues that could occur when creating applications on different platforms. By doing this, it not only will prevent possible library dependency issues, but also makes it possible to run the same applications on any platform. 

## Tools and Technologies
* Docker 
* Eclipse Mars 2
* Java 8
* Python 3.5.2

## Getting Started in Linux

### Installing Docker
  1. Click on this link: [Docker Website](https://docs.docker.com/engine/installation/linux/)
  2. Follow the instructions to install Docker on your Linux machine
  3. Once installation is complete, restart your laptop
  4. To verify installation, open your terminal and enter this command: 
     `docker --version` 

### Starting the Docker Daemon

## Starting the Docker Daemon in Linux
Starting the Docker Daemon is different based on what Linux Distro.
  For Debain/Ubuntu/Centos:
  ```sh
  sudo service docker start
  ```
  For Fedora:
  ```sh
  sudo systemctl start docker
  ```

## Configure work directory
In order to make plugins and projects persistent as you build and run Docker container, we need to create some folders that will be shared between the Virtual Environment and Linux host machine.
```
mkdir -p .eclipse-docker
mkdir workspace
```

## Building and Running Dockerfile
Now that you have created the two folders, just need execute the bash files already provided.
```sh
# This will build the Dockerfile (Can take a while)
source buildEclipse.sh
# This will run the Eclipse IDE within your computer
source runEclipse.sh
```
## Choosing right workspace
When you are prompted from Eclipse as to where you want your workspace to be. Put this:
```
/workspace
```
This is mainly due to this being the shared folder to save projects between the Virtual Machine and Linux host.

## Eclipse IDE not appearing
After executing the runEcilpse.sh and an error occurred, then there could be an issue with X11 forwarding. Try running this command ```xhost +``` to fix this issue. 
