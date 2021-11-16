## Build the Docker Image

```bash
~$ make build-tira-docker
```
## Local Development

0. Install the dependencies
    - [Docker](https://docs.docker.com/get-docker/)
    - VirtualBox 6.1.16 with extension pack (see [Dockerfile](https://github.com/tira-io/tira/blob/master/tira-host/build/Dockerfile) line 13ff)

1. Copy or link a tira model (i.e. the [toy model](https://github.com/tira-io/tira/tree/master/tira-model/src) at tira/tira-model/src/) to /mnt/ceph/tira/.

```bash
tira-host~$ sudo mkdir -p /mnt/ceph/tira
tira-host~$ sudo mount --bind <tira-home>/tira-model/src /mnt/ceph/tira/
```

2. (Compile and) Copy the TIRA Protocol files:

```bash
tira-protocol/~$ make build  # optional
tira/~$ sudo mv tira-host/src/tira-alias.sh /usr/bin/tira  # set tira alias to use the container on localhost
tira/~$ sudo chmod 775 /usr/bin/tira
tira/~$ mkdir -p tira-host/src/tira_host/proto
tira/~$ cp -r  tira-protocol/build/python/* tira-host/src/tira_host/proto
```

2. (optional) If you run the host with a separate user, give that user permissions on the model, i.e.:

```bash
$ sudo chown -R tira:tira /mnt/ceph/tira
```

3. Run the container

```bash
tira-host\~$ make run-tira-docker-dev
```

