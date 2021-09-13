## Local Development

### Preparation:

1. Copy or link a tira model (i.e. the [toy model](https://github.com/tira-io/tira/tree/master/tira-model/src) at tira/tira-model/src/) to /mnt/ceph/tira/.

'''bash
tira-host~# mkdir -p /mnt/ceph/tira
tira-host~# mount --bind <tira-home>/tira-model/src /mnt/ceph/tira/
tira-host~# ln -s ../tira-model/src /mnt/ceph/tira
'''

2. (optional) If you run the host with a separate user, give that user permissions on the model, i.e.:

```bash
$ sudo chown -R tira:tira /mnt/ceph/tira
```

Running a dockerized TIRA Host
---------------------

### Non-betaweb deployment

In order to successfully run dockerized TIRA Host following requirements should be met by the host machine:

- VirtualBox 6.1.16 and extension pack (see [Dockerfile](https://github.com/tira-io/tira/blob/master/tira-host/build/Dockerfile) for details)
- Docker

### Build the image

```bash
# cd .../tira/tira-host/
make build-tira-docker
```

### Run the container

```bash
# cd .../tira/tira-host
# run-tira-docker-dev target expects TIRA toy model be mounted at `/mnt/nfs/tira` and mounts `src/` and `src/tira_scripts/` folders into the container
# use tira-docker-prod to use TIRA Ceph storage `/mnt/ceph/tira/` instead
make run-tira-docker-dev
```

