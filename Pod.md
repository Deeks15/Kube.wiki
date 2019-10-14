A Pod represents a unit of deployment: a single instance of an application in Kubernetes, which might consist of either a single container or a small number of containers that are tightly coupled and that share resources.

A Pod represents processes running on your Cluster, it encapsulates -

* an application’s container (or, in some cases, multiple containers), 
* storage resources, 
* a unique network IP, and 
* options that govern how the container(s) should run. 

**Docker** is the most common container runtime used in a Kubernetes Pod, but Pods support other container runtimes as well

![](https://d33wubrfki0l68.cloudfront.net/fe03f68d8ede9815184852ca2a4fd30325e5d15a/98064/docs/tutorials/kubernetes-basics/public/images/module_03_pods.svg)


***

_**Pods in a Kubernetes cluster can be used in two main ways**_

* **Pods that run a single container**. 

The “one-container-per-Pod” model is the most common Kubernetes use case; in this case, you can think of a Pod as a wrapper around a single container, and Kubernetes manages the Pods rather than the containers directly.

* **Pods that run multiple containers that need to work together**.

A Pod might encapsulate an application composed of multiple co-located containers that are tightly coupled and need to share resources. These co-located containers might form a single cohesive unit of service–one container serving files from a shared volume to the public, while a separate “sidecar” container refreshes or updates those files. The Pod wraps these containers and storage resources together as a single manageable entity. 

![](https://github.com/Deeks15/Kube/blob/master/images/Pod1.png)


***

### Pod Lifecycle

A Pod’s status field is a PodStatus object, which has a phase field.

![](https://github.com/Deeks15/Kube/blob/master/images/PodPhases.png)


### Init Containers

_**Specialized containers that run before app containers in a Pod. Init containers can contain utilities or setup scripts not present in an app image**_


Init containers are exactly like regular containers, except:

* Init containers have separate images from app containers
* Init containers can contain utilities or custom code for setup that are not present in an app image
* Init containers can securely run utilities that would make an app container image less secure.
* Which are run before the app containers are started
* Init containers always run to completion.
* Each init container must complete successfully before the next one starts.
* A Pod cannot be Ready until all init containers have succeeded.
* If the Pod restarts, or is restarted, all init containers must execute again.

_**If a Pod’s init container fails, Kubernetes repeatedly restarts the Pod until the init container succeeds. However, if the Pod has a restartPolicy of Never, Kubernetes does not restart the Pod.**_

To specify an init container for a Pod, add the initContainers field into the Pod specification, as an array of objects of type Container, alongside the app containers array.

_**Differences with regular containers**_

* Init containers support all the fields and features of app containers, including resource limits, volumes, and security settings. However, the resource requests and limits for an init container are handled differently
* Also, init containers do not support readiness probes because they must run to completion before the Pod can be ready.
* If you specify multiple init containers for a Pod, Kubelet runs each init container sequentially. Each init container must succeed before the next can run. When all of the init containers have run to completion, Kubelet initializes the application containers for the Pod and runs them as usual


_**Examples**_

This example defines a simple Pod that has two init containers. The first waits for myservice, and the second waits for mydb. Once both init containers complete, the Pod runs the app container from its spec section.



	apiVersion: v1
	kind: Pod
	metadata:
	  name: myapp-pod
	  labels:
		app: myapp
	spec:
	  containers:
	  - name: myapp-container
		image: busybox:1.28
		command: ['sh', '-c', 'echo The app is running! && sleep 3600']
	  initContainers:
	  - name: init-myservice
		image: busybox:1.28
		command: ['sh', '-c', 'until nslookup myservice; do echo waiting for myservice; sleep 2; done;']
	  - name: init-mydb
		image: busybox:1.28
		command: ['sh', '-c', 'until nslookup mydb; do echo waiting for mydb; sleep 2; done;']




### [Container health checks/probs](https://video.twimg.com/tweet_video/DhsBnTVUcAAbjDM.mp4)

Kubernetes gives you two types of health checks (Kubelet performs a diagnostic periodically on a container)

**Readiness**

Indicates whether the Container is ready to service requests. If the readiness probe fails, the endpoints controller removes the Pod’s IP address from the endpoints of all Services that match the Pod. The default state of readiness before the initial delay is **Failure**. If a Container does not provide a readiness probe, the default state is **Success**.

**Liveness**

Indicates whether the Container is running. If the liveness probe fails, the kubelet kills the Container, and the Container is subjected to its restart policy. If a Container does not provide a liveness probe, the default state is **Success**.


**To perform a diagnostic, the kubelet calls a handler implemented by the container. There are three types of handlers:**

* **ExecAction**: Executes a specified command inside the Container. The diagnostic is considered successful if the command exits with a status code of 0.

* **TCPSocketAction**: Performs a TCP check against the Container’s IP address on a specified port. The diagnostic is considered successful if the port is open.

* **HTTPGetAction**: Performs an HTTP Get request against the Container’s IP address on a specified port and path. The diagnostic is considered successful if the response has a status code greater than or equal to 200 and less than 400.


***

# [Pod Hands-On](https://github.com/Deeks15/Kube/wiki/POD--Hands-On)