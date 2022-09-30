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

### Use TIRA with Discourse via Disraptor (optional)
If you set up Discourse with [Disraptor](https://www.disraptor.org) this will be useful information on how to make TIRA work with it.

1. Since TIRA has a legacy and a Disraptor `deployment` mode first change that to `disraptor` in the development config file `application/config/tira-application-config.dev.yml`.
2. When you set up Disraptor you set a `Disraptor App Secret Key` that allows Disraptor to communicate with your web application. Since TIRA has to evaluate that this secret is correct we have to supply it to it.
TIRA expects that secret in an environment variable called `DISRAPTOR_APP_SECRET_KEY`, so before starting your development TIRA environment with `make run-develop` or `make run-git-develop` always remember to `export DISRAPTOR_APP_SECRET_KEY=<your-secret-key>`.
3. Lastly, of course, Disraptor has to be supplied with the routes for TIRA at `Settings > Plugins > Disraptor`. Since routes may change in the future and depending on what you want to test you maybe do no need the full set of routes arranged it is recommended to take a look at `application/src/tira/urls.py`. 
Here is an example of what can be used to have access to most of the __current__ TIRA:

| From                   | To                                          | Method |
|------------------------|---------------------------------------------|--------|
| /public/tira/*wildcard | http://127.0.0.1:8080/public/tira/*wildcard | GET    |
| /task/*wildcard        | http://127.0.0.1:8080/task/*wildcard        | GET    |
| /task/*wildcard        | http://127.0.0.1:8080/task/*wildcard        | POST   |
| /api/*wildcard         | http://127.0.0.1:8080/api/*wildcard         | GET    |
| /tira-admin            | http://127.0.0.1:8080/tira-admin            | GET    |
| /tira-admin/*wildcard  | http://127.0.0.1:8080/tira-admin/*wildcard  | GET    |
| /tira-admin/*wildcard  | http://127.0.0.1:8080/tira-admin/*wildcard  | POST   |
| /static/*wildcard      | http://127.0.0.1:8080/static/*wildcard      | GET    |
| /grpc/*wildcard        | http://127.0.0.1:8080/grpc/*wildcard        | GET    |
| /grpc/*wildcard        | http://127.0.0.1:8080/grpc/*wildcard        | POST   |
| /tasks                 | http://127.0.0.1:8080/                      | GET    |
| /tira/static/*wildcard | http://127.0.0.1:8080/tira/static/*wildcard | GET    |

__NOTE__: Let's say route A gets added here first and then route B. Rails will evaluate them from latest to earliest. So when checking for a destination Rails will first look if route B matches before it checks route A and so on. This can lead to states where you might see unexpected behavior if your routes (namely these with wildcards) have interseting "To"-pools.

__NOTE__: Sometimes Rails does not instantly take in new routes so when adding new routes you might want to restart the Rails server.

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