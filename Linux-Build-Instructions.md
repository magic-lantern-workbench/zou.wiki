This page provides information on how to build and install the API component of the Kitsu tool.

# Docker Usage

## Quickstart

Don't bother with this container construction!!!

`````
docker run -d -p 80:80 --name cgwire cgwire/cgwire
`````

Your database location using this command is completely different from a standard multi-container setup. This specific image is the all-in-one testing image. Inside this single container, CGWire bundles the Kitsu frontend, the Zou API, and an embedded PostgreSQL database altogether. Stopping the container will remove the embedded PostgreSQL database. This approach is only useful to get an overview of CGWire's capabilities.

## Production Ready Docker Container

Instructions for setting up Zou for Kitsu may be found at [Kitsu Developer](https://dev.kitsu.cloud/) documentation web site.