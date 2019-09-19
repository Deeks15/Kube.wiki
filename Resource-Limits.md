**_Resource (memory, cpu) limitations_**

* Configure Default Memory Requests and Limits for a Namespace
* Configure Default CPU Requests and Limits for a Namespace
* Configure Minimum and Maximum Memory Constraints for a Namespace
* Configure Minimum and Maximum CPU Constraints for a Namespace
* Configure Memory and CPU Quotas for a Namespace
* Configure a Pod Quota for a Namespace




## Configure Default Memory Requests and Limits for a Namespace

Create a namespace so that the resources you create in this exercise are isolated from the rest of your cluster.

`kubectl create namespace default-mem-example`


### Create a LimitRange and a Pod

	apiVersion: v1
	kind: LimitRange
	metadata:
	  name: mem-limit-range
	spec:
	  limits:
	  - default:
		  memory: 512Mi
		defaultRequest:
		  memory: 256Mi
		type: Container


**Create**

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-defaults.yaml --namespace=default-mem-example`


**_Now if a Container is created in the default-mem-example namespace, and the Container does not specify its own values for memory request and memory limit, the Container is given a default memory request of 256 MiB and a default memory limit of 512 MiB._**


* **_Scenario 1_** : The Container does not specify a memory request and limit

	apiVersion: v1
	kind: Pod
	metadata:
	  name: default-mem-demo
	spec:
	  containers:
	  - name: default-mem-demo-ctr
		image: nginx


* Create

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-defaults-pod.yaml --namespace=default-mem-example`

**View Details**

`kubectl get pod default-mem-demo --output=yaml --namespace=default-mem-example`

* Delete Pod

kubectl delete pod default-mem-demo --namespace=default-mem-example