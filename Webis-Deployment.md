## Model Deployment

TIRA's models and state files are located at a separate ceph storage. It is mounted on all betaweb machines at /mnt/ceph/tira. [Details](https://git.webis.de/code-generic/code-admin-knowledge-base/-/blob/master/services/ceph/cephfs-usage.md).

## Application Deployment

The application is deployed via kubernetes. [[Push a new docker image](https://github.com/tira-io/tira/wiki/Deploying-the-Application-Module).] 

   ```bash
   tira-application/~$ make k8s-deploy-tira-application  # Remove current pods and create a new pod using the :lastest image on dockerhub.
   ```  

## Host Deployment

Deployment of TIRA host on betaweb cluster machines is done via Salt. In general, the following steps are performed on the host machines:

- applying tira salt state:
  - iptables update
  - virtualbox, extpack
  - mount /mnt/ceph/tira
  - tira user, ssh keys
  - dnsmasq config
- modifying /usr/bin/tira to execute tira commands inside the container:
  ```bash
    #!/bin/bash
    docker exec -it tira tira "$@"
  ```
- adding tira user to docker group: ```sudo usermod -aG docker tira```
- importing the specific version of TIRA host image stored at `/mnt/ceph/tira/data/tira-dockerized-host-images/tira-io-tira-host-$(VERSION).tar`
- starting tira-host container

### Test betaweb deployment
There are several betaweb machines dedicated to run test versions of tira-host images. The list `test_env_servers` of these test machines is specified in `code-saltstack/src/srv/salt/states/tira/tira-host-docker/init.sls`. Current version of test image is `/mnt/ceph/tira/data/tira-dockerized-host-images/tira-io-tira-host-0.0.3-dev.tar`.

## Administration

### Checking the logs of the web client

```bash
kubectl -n webisservices exec -ti pod/tira-bg-web-client-757cc6d9f-7zwbt -- tail -500 /usr/local/tomcat/logs/localhost.2021-04-14.log
```

### Applying the TIRA state
Run the following `salt` command on `betaweb020`:
```bash
salt 'betawebYYY.*' state.apply tira
```

### Deploying a custom branch to a non-dockerized host
Run the following `salt` command on `betaweb020`:
```bash
salt 'betawebYYY.*' state.apply tira pillar='{"tira": {"branch":"custom-branch-name"}}'
```