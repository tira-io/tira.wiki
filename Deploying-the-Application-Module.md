# Setup

## Local Dev Setup

Preparation:
1. Compile the protobuf libraries or copy the precompiled ones:
  `tira-protocol~$ make build` or
  `cp -r  tira-protocol/build/python tira-application/src/tira-proto`
2. Update the configuration 'tira-application/config/' to match your local setup 
3. (optional) Create a user named `tira` with rw-permissions on `tira_root`

Setup:
1. `~$ make setup`
  This creates the virtual environment and prepares Django's database
2. `~$ make run-dev`
  This updates the config and runs the server withing the venv. 
  NOTE: This command requires a tira user. 
OR
2. Copy the config file:
  `cp tira-application/config/settings-dev.yml tira-application/src/config/settings-dev.yml`
  Run the server from within the venv:
  `python3 src/manage.py runserver 8080`


## Docker

0. (optional) `tira-protocol~$ make build`
1. `make docker-build-tira-application`
2. `make docker-run-tira-application`
3. (optional) Publish a new version to docker hub: `make docker-publish-tira-application`

## Kubernetes

Use `make k8s-deploy-tira-application` and `make k8s-undeploy-tira-application`.
