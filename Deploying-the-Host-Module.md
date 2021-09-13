## Local Development

### Preparation:

1. CephFS TIRA storage

TIRA host requires TIRA model to be mounted at `/mnt/nfs/tira/`. Installation instructions of the CephFS client can be found [here](https://git.webis.de/code-generic/code-admin-knowledge-base/-/blob/master/services/ceph/cephfs-usage.md).

Toy model

Second option is to use [toy model](https://github.com/tira-io/tira/tree/master/tira-model/src) with the necessary minimum files mounted at `/mnt/nfs/tira/` on the local machine.

```bash
$ mkdir -p /mnt/nfs/tira
$ sudo mount --bind <tira-home>/tira-model/src /mnt/nfs/tira/
$ sudo chown -R 1010:1010 /mnt/nfs/tira #set the permissions of the mounted tira model to tira user/group
```

- Permissions of TIRA model folder contents should be set to id 1010 (the id of the tira user and group):
  - Folder ```<tira-home>/tira-host/build/initial-docker-tira-model``` in the current project is a sample TIRA data model including test Alpine Linux VM image.
```bash
$ sudo chown -R 1010:1010 <tira-home>/tira-host/build/initial-docker-tira-model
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

