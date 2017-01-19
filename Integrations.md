# Docker

## logspout

[logspout](https://github.com/gliderlabs/logspout) provides a quick and easy way to forward all Docker logs on a given host to an OK Log installation.

```sh
$ docker run --volume=/var/run/docker.sock:/var/run/docker.sock \
    gliderlabs/logspout raw+tcp://ingest.mycorp.local:7651
```
