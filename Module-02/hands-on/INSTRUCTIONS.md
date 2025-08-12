# Instructions

setup instructions

## setup

- namespace: `postgres`
- release name: `postgres-db`

### get values

```sh
helm show values oci://registry-1.docker.io/bitnamicharts/postgresql > values.yml
```


### install helm chart

```sh
helm install postgres-db oci://registry-1.docker.io/bitnamicharts/postgresql -f values.yml -n postgres --create-namespace
```


#### helm namespaces info

check what is deployed in the namespace

```shell
helm list -n postgres
```

list all

```shell
kubectl get all -n postgres
```

#### other info

labels

```shell
kubectl get pods --show-labels -n postgres
kubectl get pods -n postgres # get all pods in namespace postgres
kubectl get pod postgres-db-postgresql-0 -o jsonpath='{.metadata.labels}' -n postgres
kubectl get pod postgres-db-postgresql-0 -o jsonpath='{.metadata.labels.mypostgres}' -n postgres
```

### upgrade helm chart

```shell
helm upgrade --install postgres-db oci://registry-1.docker.io/bitnamicharts/postgresql -f values.yml -n postgres
```

### delete helm chart

```shell
helm uninstall postgres-db -n postgres
```