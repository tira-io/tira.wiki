## Development Setup

The following steps will setup a self-contained, local tira application and a mockup tira host. See [Development](#development) for more detailed options. 

0. Install Python3, pip, and virtualenv
   ```bash
   ~$ sudo apt-get update && sudo apt-get install python3 python3-pip python3-venv libmysqlclient-dev
   ```

1. Setup the local environment
   ```bash
   ~$ make setup  # This creates the virtual environment and prepares Django's database
   ```

2. Setup the local environment
   ```bash
   ~$ make run-develop  # This updates the config and runs the server within the venv.
   ```

## Docker

You can run tira in a docker container for a simple deployment. 

You need to run two docker containers for a tira-application: `registry.webis.de/code-lib/public-images/tira-application` and `registry.webis.de/code-lib/public-images/tira-application-grpc`. 

   ```bash
   ~$ docker run -d --rm --name=tira-application \
		 -p 8080:80 \
		 -v=/path/to/model:/mnt/ceph/tira \
		 registry.webis.de/code-lib/public-images/tira-application:latest

   ~$ docker run -d --rm --name=tira-application-grpc \
		-p 50052:50052 \
		 -v=/path/to/model:/mnt/ceph/tira \
		 registry.webis.de/code-lib/public-images/tira-application-grpc:latest
   ```  

## Build and Deploy

### Run the tests

   ```bash
   application/src~$ python3 manage.py test test tira/tests/  # run all tests in application/src/tira/tests
   application/src~$ python3 manage.py test test tira/tests/tests.py  # run an individual test module
   ```  

### Deploy on Kubernetes

- Add the discourse secret in the namespace via: `tira-host/src/tira_scripts/k8s-deploy-discourse-api-key.sh`

### Re-build the docker images: 

   ```bash
   protocol~$ make build  # Build the protobuf libraries from source. 
   ~$ make setup  # This creates the virtual environment and prepares Django's database
   ~$ make docker-build-tira-application  # Build the docker image (deploy mode with nginx)
   ~$ make docker-run-tira-application  # Run the docker container with the make command (deploy mode)
   ~$ make docker-publish-tira-application  # (optional) Publish a new version
   ```  

These make targets from the deployment configuration: `tira/application/config/settings-deploy.yml`

### Development

The settings used for the development setup are: `tira/application/config/settings-dev.yml` 

Frequently used development commands are:

   ```bash
   application/src~$ python3 manage.py runserver 8080  # Start the application without any grpc server
   application/src~$ python3 manage.py grpc_server  # Start only the application's grpc server
   application/src~$ python3 manage.py run_develop  # Start the application and  the application's grpc server. This is used in make run-develop and the container
   application/src~$ python3 manage.py run_mockup  # Start the application, the application's grpc server, and a mock host grpc server that will reply to the application with fake commands. This is the simplest way to develop the application.
   ```  

## Troubleshooting

If there are problems with the precompiled protobuf parser, you can recompile them from the `tira/protocol` repository and copy them to `tira/application/src/tira/proto`. 

### Setup on MacOS (Monterey/M1)

Note: this is experimental. I list the steps that worked for me. 

0. Install required software 
   ```bash
   ~$ brew install python@3.10 pipenv pyvenv mariadb uwsgi
   ```
1. Go to tira/application/config/tira-application-config.dev.yml and change `tira_root` to the model you want to use. 
2. Build the venv and install requirements. I did this manually here to avoid the chaos with macs aliases, but in theory, you can probably use make setup 
   ```bash
   ~$ cd tira/application
   ~$ python3.10 -m venv venv
   ~$ source venv/bin/activat
   ~$ pip install -r requirements.txt
   ```

3. Run the makefile at least once. This copies the config and runs manage.py index_model once. 
   ```bash
   ~$ cd tira/application
   ~$ make setup
   ```

Final Notes: I had some problems with the uwsgi installation, but the guile above should work. I have not tested every feature yet. 