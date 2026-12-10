# Docker basics: Run your first container

Use a VS Code terminal where the `docker` command is available. On Windows,
install and start Docker Desktop first. If you use Ubuntu on WSL, enable its
WSL integration in Docker Desktop.

Docker runs programs in containers. An image is the packaged template Docker
uses to create a container.

## Check Docker

```bash
docker version
```

The output should include both a Client and a Server section. If the command
is not found, Docker's command-line tool is not available in this terminal. If
the Server section is missing, start Docker Desktop and try again.

## Run the test image

```bash
docker run --rm hello-world
```

Docker downloads the `hello-world` image if needed, creates a container from
it, and runs its test program. `--rm` removes the stopped container afterward;
the downloaded image remains available on your computer.

## Open a small Linux container

Run an interactive Alpine Linux container:

```bash
docker run --rm -it alpine:latest sh
```

You are now at a shell inside the container. Try a few commands there:

```sh
cat /etc/os-release
pwd
ls
```

Type `exit` to leave the container. Because it was started with `--rm`, Docker
removes the container when you exit. The `alpine:latest` image remains
available for another run.

## Practice

Run a command in a fresh container without opening an interactive shell:

```bash
docker run --rm alpine:latest echo 'Hello from a container'
```

Change the message and run it again. Each run creates a new container from the
same image.