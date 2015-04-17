Docker is a powerful solution which can be used for software sharing.

## Installation

Available as package in most distributions
Ubuntu

Install package:

  `apt-get install docker.io`

Add users to docker group (relogin required)

  `usermod -a -G docker [you]`

Optional steps:

docker is a kde application thus Docker is called docker.io, you can define a shortcut to Docker (and makes you commands shorter)

  `ln -sf /usr/bin/docker.io /usr/bin/docker`

Docker provides a convenient auto completion function, to enable it:

 ` sed -i '$acomplete -F _docker docker' /etc/bash_completion.d/docker.io`

## Getting started

Search for images in dockerhub:

  `docker search ubuntu`

Start a container in interactive mode:

   `docker run -t -i ubuntu /bin/bash`

 Start a container in demon mode:

  ` docker run -p 8080:8080 -d -e EXIST_ADMIN_PASSWORD=pass dariah/exist:latest`

List of running containers:

` docker ps`

Kill container:

 `docker kill container-name`

Commit changes in image:

  `docker commit image `

Publish image:

 ` docker tag image dariah/name:latest`

  `docker push dariah/name:latest`


## Using existing Dariah images
There is a constant effort to provide Docker images for more and more Dariah services. You can view the current list on the: [Dariah DockerHub](https://registry.hub.docker.com/repos/dariah/) or by using command line tool:

 `docker search dariah`

To run an application available in Dariah DockerHub repository:

 `docker run -d -P  dariah/voyant`