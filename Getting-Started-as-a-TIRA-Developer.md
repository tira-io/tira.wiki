To setup TIRA for development follow these steps:

## 1. System
1. Make sure you are on Ubuntu 20.04 LTS or keep in mind the following instructions might differ for your system.
2. Mount the tira [toy model](https://github.com/tira-io/tira/tree/master/model/src) (at tira/model/src/) to /mnt/ceph/tira/.
   ```bash
    tira~$ sudo mkdir -p /mnt/ceph/tira
    tira~$ sudo mount --bind <tira-home>/model/src /mnt/ceph/tira/
   ```
   NOTE: The toy model is only a reduced version of the full TIRA model. If in the future, the toy model does not suffice for your advanced development projects, you should mount the real model to /mnt/ceph/tira/ instead, BUT: keep in mind, that any changes you make to the real model in development will be applied to the live TIRA.

## 2. Deploy the Application Module

1. Follow the instructions on [this page](https://github.com/tira-io/tira/tree/master/application)
   
NOTE: These instructions describe two options for deploying the application module: 1) setting up tira locally and 2) setting it up in a locally run docker container. You will need to do both options, but run only one. Which one to run depends on the use case: The local installation of the application module is used when developing application components (so that a debugger can be attached to it). The application in the docker container can be used, when debugging or developing the host module (setup described in the next step), and the app only needs to respond but is no target of debugging.

## 3. Deploy the Host Module
   ```bash
    host\~$ make run-tira-docker-dev
   ```

NOTE: Developing the host module is done either within this locally run docker container or on a specific remote machine in the cluster (in the webis cluster it is beatweb111, but check with other developers to confirm). The latter option is only used for anything that has to do with the VMs (mostly: making changes to the scripts in host/src/tira_scripts). The first option is used for developing everything else in the host module.

