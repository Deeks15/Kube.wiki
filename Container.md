## Images

You create your Docker image and push it to a registry before referring to it in a Kubernetes pod.

**_Image pull policy_**

* The default pull policy is **IfNotPresent** which causes the Kubelet to skip pulling an image if it already exists
* If you would like to always force a pull, you can do one of the following
1. Set the **imagePullPolicy** of the container to **Always**.
1. Omit the **imagePullPolicy** and use **:latest** as the tag for the image to use.
1. Omit the **imagePullPolicy** and the tag for the image to use.

**_Using a Private Registry_**

Private registries may require keys to read images from them. Credentials can be provided in several ways
* Using Google Container Registry
* Using Amazon Elastic Container Registry (ECR)
* Using Oracle Cloud Infrastructure Registry (OCIR)
* Using Azure Container Registry (ACR)
* Using IBM Cloud Container Registry


**_Configuring Nodes to Authenticate to a Private Registry_**

Docker stores keys for private registries in the $HOME/.dockercfg or $HOME/.docker/config.json file. If you put the same file in the search paths list below, kubelet uses it as the credential provider when pulling images

* {--root-dir:-/var/lib/kubelet}/config.json
* {cwd of kubelet}/config.json
* ${HOME}/.docker/config.json
* /.docker/config.json
* {--root-dir:-/var/lib/kubelet}/.dockercfg
* {cwd of kubelet}/.dockercfg
* ${HOME}/.dockercfg
* /.dockercfg


**_Specifying ImagePullSecrets on a Pod_**

A Kubernetes cluster uses the Secret of docker-registry type to authenticate with a container registry to pull a private image

If you already ran docker login, you can copy that credential into Kubernetes:

`kubectl create secret generic regcred --from-file=.dockerconfigjson=<path/to/.docker/config.json> --type=kubernetes.io/dockerconfigjson`


`kubectl create secret docker-registry <name> --docker-server=DOCKER_REGISTRY_SERVER --docker-username=DOCKER_USER --docker-password=DOCKER_PASSWORD --docker-email=DOCKER_EMAIL`

