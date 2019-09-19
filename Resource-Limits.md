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


### **_Scenario 1_** : The Container does not specify a memory request and limit

	apiVersion: v1
	kind: Pod
	metadata:
	  name: default-mem-demo
	spec:
	  containers:
	  - name: default-mem-demo-ctr
		image: nginx


_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-defaults-pod.yaml --namespace=default-mem-example`

_View Details_

`kubectl get pod default-mem-demo --output=yaml --namespace=default-mem-example`

_Delete Pod_

`kubectl delete pod default-mem-demo --namespace=default-mem-example`


### **_Scenario 2_** : Specify Container’s limit, but not its request

	apiVersion: v1
	kind: Pod
	metadata:
	  name: default-mem-demo-2
	spec:
	  containers:
	  - name: default-mem-demo-2-ctr
		image: nginx
		resources:
		  limits:
			memory: "1Gi"


_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-defaults-pod-2.yaml --namespace=default-mem-example`

_View Details_

`kubectl get pod default-mem-demo-2 --output=yaml --namespace=default-mem-example`

_Delete Pod_

`kubectl delete pod default-mem-demo-2 --namespace=default-mem-example`

### **_Scenario 3_** : Specify a container’s request, but not its limit

	apiVersion: v1
	kind: Pod
	metadata:
	  name: default-mem-demo-3
	spec:
	  containers:
	  - name: default-mem-demo-3-ctr
		image: nginx
		resources:
		  requests:
			memory: "128Mi"


_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-defaults-pod-3.yaml --namespace=default-mem-example`

_View Details_

`kubectl get pod default-mem-demo-3 --output=yaml --namespace=default-mem-example`

_Delete Pod_

`kubectl delete pod default-mem-demo-3 --namespace=default-mem-example`


**_Important_**

If your namespace has a resource quota, it is helpful to have a default value in place for memory limit. Here are two of the restrictions that a resource quota imposes on a namespace:

* Every Container that runs in the namespace must have its own memory limit.
* The total amount of memory used by all Containers in the namespace must not exceed a specified limit.

If a Container does not specify its own memory limit, it is given the default limit, and then it can be allowed to run in a namespace that is restricted by a quota


***

## Configure Default CPU Requests and Limits for a Namespace

Create a namespace so that the resources you create in this exercise are isolated from the rest of your cluster.

`kubectl create namespace default-cpu-example`

### Create a LimitRange and a Pod

	apiVersion: v1
	kind: LimitRange
	metadata:
	  name: cpu-limit-range
	spec:
	  limits:
	  - default:
		  cpu: 1
		defaultRequest:
		  cpu: 0.5
		type: Container

**Create**

`kubectl apply -f https://k8s.io/examples/admin/resource/cpu-defaults.yaml --namespace=default-cpu-example`

**_Now if a Container is created in the default-cpu-example namespace, and the Container does not specify its own values for CPU request and CPU limit, the Container is given a default CPU request of 0.5 and a default CPU limit of 1._**

### **_Scenario 1_** : The Container does not specify a cpu request and limit

	apiVersion: v1
	kind: Pod
	metadata:
	  name: default-cpu-demo
	spec:
	  containers:
	  - name: default-cpu-demo-ctr
		image: nginx

_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/cpu-defaults-pod.yaml --namespace=default-cpu-example`

_View Details_

`kubectl get pod default-cpu-demo --output=yaml --namespace=default-cpu-example`

_Delete Pod_

`kubectl delete pod default-cpu-demo --namespace=default-cpu-example`



### **_Scenario 2_** : Specify Container’s limit, but not its request

		apiVersion: v1
	kind: Pod
	metadata:
	  name: default-cpu-demo-2
	spec:
	  containers:
	  - name: default-cpu-demo-2-ctr
		image: nginx
		resources:
		  limits:
			cpu: "1"


_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/cpu-defaults-pod-2.yaml --namespace=default-cpu-example`

_View Details_

`kubectl get pod default-cpu-demo-2 --output=yaml --namespace=default-cpu-example`

_Delete Pod_

`kubectl delete pod default-cpu-demo-2 --namespace=default-cpu-example`


### **_Scenario 3_** : Specify a container’s request, but not its limit

	apiVersion: v1
	kind: Pod
	metadata:
	  name: default-cpu-demo-3
	spec:
	  containers:
	  - name: default-cpu-demo-3-ctr
		image: nginx
		resources:
		  requests:
			cpu: "0.75"


_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/cpu-defaults-pod-3.yaml --namespace=default-cpu-example`

_View Details_

`kubectl get pod default-cpu-demo-3 --output=yaml --namespace=default-cpu-example`

_Delete Pod_

`kubectl delete pod default-cpu-demo-3 --namespace=default-cpu-example`


**_Important_**

If your namespace has a resource quota, it is helpful to have a default value in place for CPU limit. Here are two of the restrictions that a resource quota imposes on a namespace:

* Every Container that runs in the namespace must have its own CPU limit.
* The total amount of CPU used by all Containers in the namespace must not exceed a specified limit.

If a Container does not specify its own CPU limit, it is given the default limit, and then it can be allowed to run in a namespace that is restricted by a quota
