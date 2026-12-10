# Docker tutorial: Work with containers

A container is an instance created from an image. It can be running or
stopped. In this lesson, start one from Alpine and inspect its lifecycle.

## Create and start a container

```bash
docker container run --detach --name linux-practice alpine:latest sleep 300
```

`run` creates a new container and starts it. `--detach` runs it in the
background, `--name` gives it an easy-to-use name, and `sleep 300` keeps it
running for five minutes.

## List containers

```bash
docker container ls
docker container ls --all
```

The first command lists running containers. The `--all` option also includes
stopped containers. `docker ps` and `docker ps --all` are shorter equivalents.

## Inspect a container

```bash
docker container inspect linux-practice
```

This prints detailed JSON information, including its image, state, network
settings, and configuration. The `State` section tells you whether it is
running or stopped.

## Stop and start the same container

```bash
docker container stop linux-practice
docker container ls --all
docker container start linux-practice
docker container ls
```

`stop` asks the running container to stop. `start` restarts that existing
container; it does not create another one. By contrast, `run` creates a new
container.

## Remove the practice container

Stop it, then remove the stopped container:

```bash
docker container stop linux-practice
docker container rm linux-practice
docker container ls --all
```

Removing a container does not remove its image. This lesson uses no mounted
folders or volumes, so files written inside this practice container are
discarded when the container is removed.

## Practice

Create a container named `second-practice` from `alpine:latest`, list it,
inspect it, stop it, start it again, and remove it when finished. Use the same
name for each command.