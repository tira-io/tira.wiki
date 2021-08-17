# Setup

## Local Development

### Preparation:

0. (optional) Install Protobuf if you want to compile the protobuf files from scratch. 
   ```bash
   tira-protocol~$ make build
   ```


1. Copy the (pre)compiled ones:
   ```bash
   tira/~$ mkdir -p tira-application/src/tira/proto
   tira/~$ cp -r  tira-protocol/build/python/* tira-application/src/tira/proto
   ```

2. Update the configuration `tira-application/config/settings-dev.yml` to match your local setup 

3. (optional) Create a user named `tira` with rw-permissions on the `tira_root` specified in the configuration above.

4. (optional) Setup the mock-host:

   ```bash
   # in the settings .yaml, change the `grpc_host` key to `local`
   tira/tira-application/test/grpc~$ python3 test_grpc_host_server.py
   ```

### Setup:
NOTE: When using the tira user, make sure the tira user can write at tira-root and read/write at the tira-application sources. Then run the following commands after `su tira`.

   ```bash
   ~$ make setup  # This creates the virtual environment and prepares Django's database
   ~$ make run-dev  # This updates the config and runs the server within the venv.
   ```

OR

   ```bash  
   ~$ make setup  # This creates the virtual environment and prepares Django's database
   ~$ cp tira-application/config/settings-dev.yml tira-application/src/config/settings-dev.yml  # Copy the config file:
   (venv) ~$ python3 src/manage.py runserver 8080  # Run the server from within the venv
   ```  

## Docker

   ```bash
   tira-protocol~$ make build  # (optional) Build the protobuf libraries from source. 
   ~$ make docker-build-tira-application  # Build the docker image (deploy mode with nginx)
   ~$ make docker-run-tira-application  # Run the docker container with the make command (deploy mode)
   ~$ make docker-publish-tira-application  # (optional) Publish a new version to docker hub
   ```  

## Kubernetes

   ```bash
   ~$ make k8s-deploy-tira-application  # Remove current pods and create a new pod using the :lastest image on dockerhub.
   ```  