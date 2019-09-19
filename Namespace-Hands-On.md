## Configure "Default" Memory Requests and Limits for a Namespace
* How to configure default memory requests and limits for a namespace. 
* If a Container is created in a namespace that has a default memory limit, and the Container does not specify its own memory limit, then the Container is assigned the default memory limit. 


_**Create a namespace so that the resources you create in this exercise are isolated from the rest of your cluster.**_

`kubectl create namespace default-mem-example`

**_Create a LimitRange and a Pod_**

_Limit Range is a policy to constrain resource by Pod or Container in a namespace._

**_Memory_**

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


**_Max & Min_**

_The maximum and minimum memory constraints imposed on a namespace by a LimitRange are enforced only when a Pod is created or updated. If you change the LimitRange, it does not affect Pods that were created previously._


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


**_CPU_**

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


**_Max & Min_**

_The maximum and minimum CPU constraints imposed on a namespace by a LimitRange are enforced only when a Pod is created or updated. If you change the LimitRange, it does not affect Pods that were created previously_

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

Create the LimitRange in the default-mem-example namespace

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-defaults.yaml --namespace=default-mem-example`


**_Now if a Container is created in the default-mem-example namespace, and the Container does not specify its own values for memory request and memory limit, the Container is given a default memory request of 256 MiB and a default memory limit of 512 MiB._**

**_Example_**

        apiVersion: v1
        kind: Pod
        metadata:
            name: default-mem-demo
        spec:
            containers:
            - name: default-mem-demo-ctr
              image: nginx


Create the Pod.

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-defaults-pod.yaml --namespace=default-mem-example`

View detailed information about the Pod:

`kubectl get pod default-mem-demo --output=yaml --namespace=default-mem-example`

Delete your Pod:

kubectl delete pod default-mem-demo --namespace=default-mem-example



## What if you specify a Container’s limit, but not its request?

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

Create the Pod:

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-defaults-pod-2.yaml --namespace=default-mem-example`

View detailed information about the Pod:

kubectl get pod default-mem-demo-2 --output=yaml --namespace=default-mem-example

Delete your Pod:

kubectl delete pod default-mem-demo-2 --namespace=default-mem-example

### What if you specify a Container’s request, but not its limit?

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


Create the Pod:

`kubectl apply -f https://k8s.io/examples/admin/resource/memory-defaults-pod-3.yaml --namespace=default-mem-example`

View the Pod’s specification:

`kubectl get pod default-mem-demo-3 --output=yaml --namespace=default-mem-example`


Delete your Pod:

kubectl delete pod default-mem-demo-3 --namespace=default-mem-example

***

**_Important_**


If your namespace has a resource quota, it is helpful to have a default value in place for memory limit. Here are two of the restrictions that a resource quota imposes on a namespace:

* Every Container that runs in the namespace must have its own memory limit.
* The total amount of memory used by all Containers in the namespace must not exceed a specified limit.

If a Container does not specify its own memory limit, it is given the default limit, and then it can be allowed to run in a namespace that is restricted by a quota.




