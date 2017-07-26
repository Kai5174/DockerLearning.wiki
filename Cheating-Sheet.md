# Commands
<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Commands](#commands)
	- [Basic Command](#basic-command)
	- [Static Files](#static-files)
	- [Docker images](#docker-images)

<!-- /TOC -->
## Basic Command
> here the image name is **busybox**

- `docker run SHELLCOMMAND`: Attend command would be executed in the docker machine.
- `docker ps -a`: Show the currently docker container
- `docker run -it busybox sh`: Give you the shell of the container
- `docker rm 305297d7a235 ff0a5c3750b9`: would remove the container. Each time you run `docker run` will create a new container which will eat up your memory disk, so that you need to remove it for your computer sake.
- `docker rm $(docker ps -a -q -f status=exited)`: would remove all containers with **exist** status.
- `docker run --rm`: would remove the container once it exit.
- `docker rmi`: would remove the image.

## Static Files

1. Download the images of static files
```
docker run prakhar1989/static-site
```

2. Run the container in the **detach** mode
```
docker run -d -P --name static-site prakhar1989/static-site
```
Or you can run it with assigned port number
```
docker run -p 8888:80 prakhar1989/static-site
```

3. you can stop the **detach** mode by
```
docker stop
```

## Docker images
- `docker images`: can view the local images of the docker
