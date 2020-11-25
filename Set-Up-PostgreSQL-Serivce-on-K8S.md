## NFS Approach

### Preparation

Prepare a k8s cluster composed of one master node and two worker nodes.

Follow the steps in [NFS](https://www.linuxidc.com/Linux/2018-11/155331.htm). Set up an NFS server on a single VM. Install NFS client on each node of k8s.

### Start Postgresql Service

On the master node, type the following commands:

```
kubectl apply -k github.com/zalando/postgres-operator/manifests
kubectl apply -f https://raw.githubusercontent.com/zalando/postgres-operator/master/manifests/minimal-postgres-manifest.yaml
```

After these two commands, type `kubectl get po`, you will find a pending pod, which is the first instance we want to create.

Next add two persistent volumes to k8s. The purpose is to specify the location of data storage on NFS server.

First ensure two directories on NFS server are specified for storage according to [NFS](https://www.linuxidc.com/Linux/2018-11/155331.htm). Create two [pv.yaml](https://github.com/scienterprise/CloudTides/blob/master/postgresql/pv.yaml) on master node with NFS server IP and path correctly specified. Create the two `pv` with `kubectl`

```
kubectl create -f pv1.yaml
kubectl create -f pv2.yaml
```

The postgresql server is now running. Expose the service with node port 30123, the `yaml` file can be found at [svc.yaml](https://github.com/scienterprise/CloudTides/blob/master/postgresql/svc.yaml)

```
kubectl apply -f svc.yaml
```

Get the password,

```
kubectl get secret postgres.acid-minimal-cluster.credentials -o 'jsonpath={.data.password}' | base64 -d
```

You can now access the database server through [pgadmin](https://www.pgadmin.org/).

## Local Storage Approach
https://severalnines.com/database-blog/using-kubernetes-deploy-postgresql