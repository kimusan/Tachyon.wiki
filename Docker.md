## Installation

Check Docker Hub for current image name and tags.

`docker pull kimusan/tachyon:latest`

https://github.com/kimusan/Tachyon/pkgs/container/tachyon

`docker pull ghcr.io/kimusan/tachyon:latest`

This version uses https://github.com/docker-mailserver/docker-mailserver

Other docker examples are here:
https://github.com/kimusan/Tachyon/tree/master/examples/docker

Also read:
- https://github.com/kimusan/Tachyon/issues/44
- https://github.com/kimusan/Tachyon/issues/965

## Persistent data
The volume is located at `/var/lib/tachyon`.
Read more info at https://docs.docker.com/get-started/05_persisting_data/

## readonly configuration mount
Currently not possible.
