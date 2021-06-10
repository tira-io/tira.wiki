# Setup

## Local Dev Setup

### Preparation:

1. Compile the protobuf libraries or copy the precompiled ones:
   ```bash
   tira-protocol~$ make build  # or
   ~$ cp -r  tira-protocol/build/python tira-application/src/tira-proto
   ```

2. Update the configuration `tira-application/config/settings-dev.yml` to match your local setup 

3. (optional) Create a user named `tira` with rw-permissions on `tira_root`

### Setup:

1. This creates the virtual environment and prepares Django's database
 
   ```bash
   ~$ make setup
   ```

2. This updates the config and runs the server withing the venv. NOTE: This command requires a tira user. 

   ```bash
   ~$ make run-dev
   ```
 
OR

2. Copy the config file:

   ```bash
   ~$ cp tira-application/config/settings-dev.yml tira-application/src/config/settings-dev.yml
   ```  

   Run the server from within the venv:

   ```bash
   (venv) ~$ python3 src/manage.py runserver 8080
   ```  


## Docker

0. (optional) Build the protobuf libraries from source. 

   ```bash
   tira-protocol~$ make build
   ``` 

1. Build the docker image (deploy mode with nginx)

   ```bash
   ~$ make docker-build-tira-application
   ```  

2. Run the docker container with the make command (deploy mode)

   ```bash
   ~$ make docker-run-tira-application
   ```  

3. (optional) Publish a new version to docker hub: 

   ```bash
   ~$ make docker-publish-tira-application
   ```  


## Kubernetes

1. Remove current pods and create a new pod using the :lastest image on dockerhub.

   ```bash
   ~$ make k8s-deploy-tira-application
   ```  