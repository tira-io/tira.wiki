To start developing the TIRA-Platform, you must setup TIRA locally on your machine (preferably Ubuntu). To do this, follow these steps:

## 1. System
1. Make sure you are on Ubuntu 20.04 LTS or keep in mind the following instructions might differ for your system.
2. Install the dependencies
    - Docker (for more infos see their [installation guide](https://docs.docker.com/get-docker/))
    ```bash
     ~$ sudo apt-get remove docker docker-engine docker.io containerd runc
     ~$ sudo apt-get update
     ~$ sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release
     ~$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
     ~$ echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    ```
    - VirtualBox 6.1.26 with extension pack (for more infos see their [installation guide](https://www.virtualbox.org/wiki/Linux_Downloads))
    ```bash
    ~$ wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -
    ~$ wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -

    ~$ echo "deb [arch=amd64] http://download.virtualbox.org/virtualbox/debian $(lsb_release -cs) contrib" | sudo tee -a /etc/apt/sources.list.d/virtualbox.list

    ~$ sudo apt-get update && sudo apt-get install -y --no-install-recommends --allow-unauthenticated virtualbox-6.1
    ~$ wget https://download.virtualbox.org/virtualbox/6.1.26/Oracle_VM_VirtualBox_Extension_Pack-6.1.26.vbox-extpack
    
    ~$ echo "y" | sudo VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-6.1.26.vbox-extpack
    ~$ rm Oracle_VM_VirtualBox_Extension_Pack-6.1.26.vbox-extpack
    ```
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
   tira-protocol~$ sudo make build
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
tira~$ mkdir -p tira-host/src/tira_host/proto
tira~$ cp -r  tira-protocol/build/python/* tira-host/src/tira_host/proto
```

3. Run the container
```bash
tira-host~$ make run-tira-docker-dev
```

