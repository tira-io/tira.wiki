## Build the Docker Image

```bash
~$ make build-tira-docker
```
## Local Development

0. Install the dependencies
    - [Docker](https://docs.docker.com/get-docker/)
    - VirtualBox 6.1.18 with extension pack (see [Dockerfile](https://github.com/tira-io/tira/blob/master/host/build/Dockerfile) line 13ff)

1. Copy or link a tira model (i.e. the [toy model](https://github.com/tira-io/tira/tree/master/model/src) at tira/model/src/) to /mnt/ceph/tira/.

```bash
host~$ sudo mkdir -p /mnt/ceph/tira
host~$ sudo mount --bind <tira-home>/model/src /mnt/ceph/tira/
```

2. (Compile and) Copy the TIRA Protocol files:

```bash
protocol/~$ make build  # optional
tira/~$ mkdir -p host/src/tira_host/proto
tira/~$ cp -r  protocol/build/python/* host/src/tira_host/proto
```

2. Give the tira user (id 1010) permissions on the model, i.e.:

```bash
$ sudo chown -R 1010:1010 /mnt/ceph/tira
```

3. Run the container

```bash
host\~$ make run-tira-docker-dev
```

