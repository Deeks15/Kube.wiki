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

**Now if a Container is created in the default-cpu-example namespace, and the Container does not specify its own values for CPU request and CPU limit, the Container is given a default CPU request of 0.5 and a default CPU limit of 1._**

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


***

## Configure Minimum and Maximum Memory Constraints for a Namespace

Create a namespace so that the resources you create in this exercise are isolated from the rest of your cluster.

`kubectl create namespace constraints-mem-example`


### Create a LimitRange and a Pod

	apiVersion: v1
	kind: LimitRange
	metadata:
	  name: mem-min-max-demo-lr
	spec:
	  limits:
	  - max:
		  memory: 1Gi
		min:
		  memory: 500Mi
		type: Container

**Create**

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-constraints.yaml --namespace=constraints-mem-example`


**_Now whenever a Container is created in the constraints-mem-example namespace, Kubernetes performs these steps:_**

* **_If the Container does not specify its own memory request and limit, assign the default memory request and limit to the Container._**
* **_Verify that the Container has a memory request that is greater than or equal to 500 MiB._**
* **_Verify that the Container has a memory limit that is less than or equal to 1 GiB._**


### **_Scenario 1_** : The Container manifest specifies a memory request of 600 MiB and a memory limit of 800 MiB

	apiVersion: v1
	kind: Pod
	metadata:
	  name: constraints-mem-demo
	spec:
	  containers:
	  - name: constraints-mem-demo-ctr
		image: nginx
		resources:
		  limits:
			memory: "800Mi"
		  requests:
			memory: "600Mi"

_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-constraints-pod.yaml --namespace=constraints-mem-example`

_View Details_

`kubectl get pod constraints-mem-demo --output=yaml --namespace=constraints-mem-example`

_Delete Pod_

`kubectl delete pod constraints-mem-demo --namespace=constraints-mem-example`


### **_Scenario 2_** : Attempt to create a Pod that exceeds the maximum memory constraint

	apiVersion: v1
	kind: Pod
	metadata:
	  name: constraints-mem-demo-2
	spec:
	  containers:
	  - name: constraints-mem-demo-2-ctr
		image: nginx
		resources:
		  limits:
			memory: "1.5Gi"
		  requests:
			memory: "800Mi"


_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-constraints-pod-2.yaml --namespace=constraints-mem-example`


### **_Scenario 3_** : Attempt to create a Pod that does not meet the minimum memory request

	apiVersion: v1
	kind: Pod
	metadata:
	  name: constraints-mem-demo-2
	spec:
	  containers:
	  - name: constraints-mem-demo-2-ctr
		image: nginx
		resources:
		  limits:
			memory: "1.5Gi"
		  requests:
			memory: "800Mi"

_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-constraints-pod-3.yaml --namespace=constraints-mem-example`


### **_Scenario 4_** : Create a Pod that does not specify any memory request or limit

	apiVersion: v1
	kind: Pod
	metadata:
	  name: constraints-mem-demo-4
	spec:
	  containers:
	  - name: constraints-mem-demo-4-ctr
		image: nginx

_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-constraints-pod-4.yaml --namespace=constraints-mem-example`

_Create_

`kubectl get pod constraints-mem-demo-4 --namespace=constraints-mem-example --output=yaml`

_Delete_

`kubectl delete pod constraints-mem-demo-4 --namespace=constraints-mem-example`



**_Important_**

The maximum and minimum memory constraints imposed on a namespace by a LimitRange are enforced only when a Pod is created or updated. If you change the LimitRange, it does not affect Pods that were created previously



***


## Configure Minimum and Maximum CPU Constraints for a Namespace

Create a namespace so that the resources you create in this exercise are isolated from the rest of your cluster.

`kubectl create namespace constraints-cpu-example`


### Create a LimitRange and a Pod

	apiVersion: v1
	kind: LimitRange
	metadata:
	  name: cpu-min-max-demo-lr
	spec:
	  limits:
	  - max:
		  cpu: "800m"
		min:
		  cpu: "200m"
		type: Container

**Create**

`kubectl apply -f https://k8s.io/examples/admin/resource/cpu-constraints.yaml --namespace=constraints-cpu-example`

**View**

`kubectl get limitrange cpu-min-max-demo-lr --output=yaml --namespace=constraints-cpu-example`

**_Now whenever a Container is created in the constraints-cpu-example namespace, Kubernetes performs these steps:_**

* **_If the Container does not specify its own CPU request and limit, assign the default CPU request and limit to the Container._**
* **_Verify that the Container specifies a CPU request that is greater than or equal to 200 millicpu_**
* **_Verify that the Container specifies a CPU limit that is less than or equal to 800 millicpu._**


### **_Scenario 1_** : Container manifest specifies a CPU request of 500 millicpu and a CPU limit of 800 millicpu.

	apiVersion: v1
	kind: Pod
	metadata:
	  name: constraints-cpu-demo
	spec:
	  containers:
	  - name: constraints-cpu-demo-ctr
		image: nginx
		resources:
		  limits:
			cpu: "800m"
		  requests:
			cpu: "500m"

_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/cpu-constraints-pod.yaml --namespace=constraints-cpu-example`

_View Details_

`kubectl get pod constraints-cpu-demo --output=yaml --namespace=constraints-cpu-example`

_Delete Pod_

`kubectl delete pod constraints-cpu-demo --namespace=constraints-cpu-example`


### **_Scenario 2_** : Attempt to create a Pod that exceeds the maximum CPU constraint

	apiVersion: v1
	kind: Pod
	metadata:
	  name: constraints-cpu-demo-2
	spec:
	  containers:
	  - name: constraints-cpu-demo-2-ctr
		image: nginx
		resources:
		  limits:
			cpu: "1.5"
		  requests:
			cpu: "500m"


_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/cpu-constraints-pod-2.yaml --namespace=constraints-cpu-example`


### **_Scenario 3_** : Attempt to create a Pod that does not meet the minimum CPU request

		apiVersion: v1
	kind: Pod
	metadata:
	  name: constraints-cpu-demo-4
	spec:
	  containers:
	  - name: constraints-cpu-demo-4-ctr
		image: nginx
		resources:
		  limits:
			cpu: "800m"
		  requests:
			cpu: "100m"

_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/cpu-constraints-pod-3.yaml --namespace=constraints-cpu-example`


### **_Scenario 4_** : Create a Pod that does not specify any CPU request or limit

	apiVersion: v1
	kind: Pod
	metadata:
	  name: constraints-cpu-demo-4
	spec:
	  containers:
	  - name: constraints-cpu-demo-4-ctr
		image: vish/stress

_Create_

`kubectl apply -f https://k8s.io/examples/admin/resource/cpu-constraints-pod-4.yaml --namespace=constraints-cpu-example`

_Create_

`kubectl get pod constraints-cpu-demo-4 --namespace=constraints-cpu-example --output=yaml`

_Delete_

`kubectl delete pod constraints-cpu-demo-4 --namespace=constraints-cpu-example`



**_Important_**

The maximum and minimum CPU constraints imposed on a namespace by a LimitRange are enforced only when a Pod is created or updated. If you change the LimitRange, it does not affect Pods that were created previously



***
