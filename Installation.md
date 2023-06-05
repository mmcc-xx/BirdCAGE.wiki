# Installation

For these installation instructions, I'm assuming that...
* Docker is installed
* Docker can be run without sudo
* docker-compose is installed
* You know the IP address of the computer you'll be running this on
* You know how to do some stuff from the command line and how to edit text files

If you are fuzzy on any of these but want to get this software running, please post something in the Discussions and I'll try to get you going.

Moving on...
1. Create a new directory in your home directory called birdcage
1. Inside birdcage, create a file called docker-compose.yml. Open this file up in a text editor
1. Copy all of the text from the [docker-compose file](https://raw.githubusercontent.com/mmcc-xx/BirdCAGE/main/docker-compose.yml) in the repo into your docker-compose.yml file.
1. Replace 192.168.1.75 with the IP address of your computer. There are **3 places**.
1. Save the docker-compose.yml file
1. Open up a command line session, if you haven't already, and go into the birdcage directory
1. execute the command `docker-compose up -d`

That's it. The software is installed and running. Time to set your preferences and tell it where to get audio.