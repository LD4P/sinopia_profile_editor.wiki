https://docs.docker.com

### Docker terminology
- A docker **image** is like a known recipe.
- A docker **container** is a running instance of an image

### Docker on Mac
- if brew install docker doesn't work (`Error: go: version missing for "gotools" resource!`), you can download docker directly from https://store.docker.com/editions/community/docker-ce-desktop-mac. 

### Docker commands
- help command:  `docker -h`
- see what containers are running:  `docker ps`
- build command:  `docker build`
    - help for build command: `docker build -h`
    - example build command: `docker build -t ld4p/sinopia_profile_editor .`
- running a container:  you will need two port numbers;  the first is the port a user types into the browser;  the second is the port for the container (?).  Thus you get `docker run -p 8080:80 ld4p/sinopia_profile_editor:latest`
- logging into a docker container that is running: containers are assigned random names by default -- it is the last column from `docker ps`.  To log into the container: `docker exec -it random_name /bin/bash`

### Docker Hub
- https://hub.docker.com is a repository of docker images, many of them publically avail.  We intend our sinopia builds to update the sinopia docker image at docker hub, which will then be deployed to AWS.

