To start developing the TIRA-Platform, you must setup TIRA locally on your machine (preferably Ubuntu). To do this, follow these steps:

## 1. System
1. Make sure you are on Ubuntu 20.04 LTS or keep in mind the following instructions might differ for your system.
2. Install the dependencies
    - [Docker](https://docs.docker.com/get-docker/)
    - VirtualBox 6.1.16 with extension pack (see [Dockerfile](https://github.com/tira-io/tira/blob/master/tira-host/build/Dockerfile) line 13ff)
3. Mount the tira toy model (at tira/tira-model/src/) to /mnt/ceph/tira/.
   ```bash
    tira~$ sudo mkdir -p /mnt/ceph/tira
    tira~$ sudo mount --bind tira-model/src /mnt/ceph/tira/
   ```
   NOTE: The toy model is only a reduced version of the full TIRA model. If in the future, the toy model does not suffice for your advanced development projects, you should mount the real model to /mnt/ceph/tira/ instead.

## 2. Deploy the Application Module
### Preparation:

1. Compile the protobuf files from scratch. 
   ```bash
   tira-protocol~$ make build
   ```

2. Copy the compiled ones:
   ```bash
   tira~$ mkdir -p tira-application/src/tira/proto
   tira~$ cp -r  tira-protocol/build/python/* tira-application/src/tira/proto
   ```

2. Update the configuration `tira-application/config/settings-dev.yml` to match your local setup. If you are starting on a clean Ubuntu 20.04 LTS the configuration already matches your local setup and you can skip this step.

### Setup and run the application module:
1. To setup and run the application module, run the following commands:
   ```bash
   tira-application~$ make setup  # This creates the virtual environment and prepares Django's database
   tira-application~$ make run-dev  # This updates the config and runs the server within the venv.
   ```

## 3. Deploy the Host Module
1. Build the TIRA Host Docker Image
```bash
tira-host~$ make build-tira-docker
```

2. Copy the TIRA Protocol files:
```bash
tira/~$ mkdir -p tira-host/src/tira_host/proto
tira/~$ cp -r  tira-protocol/build/python/* tira-host/src/tira_host/proto
```

3. Run the container
```bash
tira-host\~$ make run-tira-docker-dev
```

