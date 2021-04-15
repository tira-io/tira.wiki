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