# Kubernetes sample apps

Two Jenkins Pipeline examples target the local Kind cluster, context `kind-lab-multi`, and namespace `sample-apps`.

- `Jenkinsfile.nginx-blue` applies `apps/nginx-blue/deployment.yaml` and waits for the deployment rollout to complete.
- `Jenkinsfile.nginx-green-broken` intentionally removes the Kubernetes `apiVersion` fields before applying the green manifest. It should fail with a manifest validation error for later investigation.

Both apps use nginx and separate labels, Deployments, and ClusterIP Services. No host ports are exposed.

## Jenkins access to Kind

Jenkins needs `kubectl` and a kubeconfig that can reach the Kubernetes API at `https://192.168.2.103:6443`. This repository provides a local Compose override that mounts `jenkins/kubeconfig` into the Jenkins container at `/var/jenkins_home/.kube/config`.

The kubeconfig is intentionally ignored by Git because it contains a service-account token. The deployer service account is bound to a Role in `sample-apps` with access to Deployments, Services, Pods, and ReplicaSets only in that namespace. It cannot administer the cluster or other namespaces.

To provision or rotate this local access from a machine with the active `kind-lab-multi` kube context:

```sh
kubectl create namespace sample-apps --dry-run=client -o yaml | kubectl apply -f -
kubectl -n sample-apps create serviceaccount jenkins-deployer --dry-run=client -o yaml | kubectl apply -f -
kubectl -n sample-apps create role jenkins-deployer --verb=get,list,watch,create,update,patch,delete --resource=deployments,services,pods,replicasets --dry-run=client -o yaml | kubectl apply -f -
kubectl -n sample-apps create rolebinding jenkins-deployer --role=jenkins-deployer --serviceaccount=sample-apps:jenkins-deployer --dry-run=client -o yaml | kubectl apply -f -
kubectl -n sample-apps create token jenkins-deployer --duration=8760h
```

Build the Jenkins image with kubectl installed, then run Jenkins with this repository's Compose override:

```sh
docker compose -f ../jenkins_master/docker-compose.yml -f docker-compose.override.yml -p jenkins_master up --build -d jenkins
```

The override mounts the kubeconfig. The Jenkins Dockerfile in `../jenkins_master` installs the kubectl client. Jenkins' persistent home volume is shared with that Compose project.

## Run the pipelines

Create two Pipeline jobs in Jenkins, each configured to check out this repository from GitHub. Set their Pipeline script paths to `Jenkinsfile.nginx-blue` and `Jenkinsfile.nginx-green-broken`, respectively. Run the blue job for a successful deployment; run the green job to reproduce the intentional invalid-manifest failure.

Check workloads with:

```sh
kubectl --context kind-lab-multi -n sample-apps get deployments,services,pods
```
