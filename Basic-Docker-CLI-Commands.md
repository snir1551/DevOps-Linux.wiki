
### Images

Command | Description
-- | --
`docker pull <image>` | Download an image from Docker Hub
`docker build -t <name> .` | Build an image from a Dockerfile
`docker images` | List all local images
`docker rmi <image>` | Remove an image
`docker rmi $(docker images -q)` | Remove all images
`docker image prune` | Remove unused images
`docker tag <image> <new-name>` | Tag an image with a new name
`docker save -o <file>.tar <image>` | Save an image to a tar archive
`docker load -i <file>.tar` | Load an image from a tar archive

-----------------------------------------------------------------

### Containers

Command | Description
-- | --
`docker run <image>` | Run a container
`docker run -it <image> bash` | Run interactively with a shell
`docker run -d <image>` | Run in detached mode
`docker run -p <host_port>:<container_port> <image>` | Map ports from container to host to allow external access
`docker ps` | List running containers
`docker ps -a` | List all containers (including stopped)
`docker stop <container>` | Stop a container
`docker start <container>` | Start a stopped container
`docker restart <container>` | Restart a container
`docker rm <container>` | Remove a container
`docker container prune` | Remove all stopped containers
`docker logs <container>` | Show container logs
`docker exec -it <container> bash` | Run a command inside a running container
`docker inspect <container>` | Show detailed info (JSON)
`docker top <container>` | Show running processes in container
`docker stats` | Show live resource usage stats
`docker stop $(docker ps -q)` | Stop all the containers

