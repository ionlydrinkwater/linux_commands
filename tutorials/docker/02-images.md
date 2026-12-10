# Docker tutorial: Work with images

An image is a read-only template used to create containers. These commands
download, list, inspect, save, and load an Alpine image.

## Download and list images

Download the image if it is not already on your computer:

```bash
docker image pull alpine:latest
```

List images stored locally:

```bash
docker image ls
docker image ls alpine
```

The second command filters the list to Alpine images. `REPOSITORY` is the
image name and `TAG` is its label; `latest` is a tag, not a guarantee that the
image is the newest version available.

## Inspect an image

```bash
docker image inspect alpine:latest
```

This prints detailed JSON metadata, including the image ID, operating system,
architecture, and configuration. To print just a few fields:

```bash
docker image inspect --format 'ID: {{.Id}} | OS: {{.Os}} | Architecture: {{.Architecture}}' alpine:latest
```

## Save an image to a file

Create a separate tag for this exercise, then save that tagged image to a tar
archive in your current folder:

```bash
docker image tag alpine:latest alpine:practice-copy
docker image save --output alpine-practice.tar alpine:practice-copy
```

The archive contains the image and its tag. It does not contain files created
inside containers.

## Load an image from a file

Remove the practice tag, then load it back from the archive:

```bash
docker image rm alpine:practice-copy
docker image load --input alpine-practice.tar
docker image ls alpine
```

`docker image load` restores the image and tag from the archive. Keep the
archive if you want to load it again. Remove only this practice archive when
you no longer need it:

```bash
rm alpine-practice.tar
```

## Practice

Repeat the save and load steps using a different tag, such as
`alpine:my-copy`. Be sure to use the same tag name when saving and removing it.