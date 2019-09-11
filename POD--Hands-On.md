# Pod creation

## Imperative style

Create and run a particular image, possibly replicated.

`kubectl run <name of pod> --image=<name of the image from registry>`

[run command docs](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#run)

***

	# Start a single instance of nginx.
	kubectl run nginx --image=nginx

	# Start a single instance of nginx and let the container expose port 8080.
	kkubectl run nginx --image=nginx --port=8080

	# Start a replicated instance of nginx.
	kubectl run nginx --image=nginx --port=8080 --replicas=5

	# Dry run. Print the corresponding API objects without creating them.
	kubectl run nginx --image=nginx --dry-run

	# Start a single instance of nginx, but overload the spec of the deployment with a partial set of values parsed from JSON.
	kubectl run nginx --image=nginx --overrides='{ "apiVersion": "v1", "spec": { ... } }'

	# Start a pod of busybox and keep it in the foreground, don't restart it if it exits.
	kubectl run -i -t busybox --image=busybox --restart=Never


## Declarative style

**nginx.yaml**

    apiVersion: v1
    kind: Pod
    metadata:
        name: nginx
    spec:
        containers:
        - name: nginx
          image: nginx
          ports:
              containerPort: 8080
    imagePullPolicy: Always


`kubectl create –f nginx.yml`


***

### Specify a memory request and a memory limit

    apiVersion: v1
    kind: Pod
    metadata:
        name: memory-demo
        namespace: mem-example
    spec:
        containers:
        - name: memory-demo-ctr
          image: polinux/stress
          resources:
              limits:
                  memory: "200Mi"
              requests:
                  memory: "100Mi"
          command: ["stress"]
          args: ["--vm", "1", "--vm-bytes", "150M", "--vm-hang", "1"]

The args section in the configuration file provides arguments for the Container when it starts. The "--vm-bytes", "150M" arguments tell the Container to attempt to allocate 150 MiB of memory.

* Create the Pod:

`kubectl apply -f https://k8s.io/examples/pods/resource/memory-request-limit.yaml --namespace=mem-example`

* Verify that the Pod Container is running:

`kubectl get pod memory-demo --namespace=mem-example`

* View detailed information about the Pod:

`kubectl get pod memory-demo --output=yaml --namespace=mem-example`

* kubectl top to fetch the metrics for the pod: (first enable addons wth  `minikube addons enable metrics-server`)

`kubectl top pod memory-demo --namespace=mem-example`

* Delete your Pod:

`kubectl delete pod memory-demo --namespace=mem-example`


***

### Exceed a Container’s memory limit
A Container can exceed its memory request if the Node has memory available. But a Container is not allowed to use more than its memory limit. If a Container allocates more memory than its limit, the Container becomes a candidate for termination.

If the Container continues to consume memory beyond its limit, the Container is terminated. 
If a terminated Container can be restarted, the kubelet restarts it, as with any other type of runtime failure.

    apiVersion: v1
    kind: Pod
    metadata:
        name: memory-demo-2
        namespace: mem-example
    spec:
        containers:
        - name: memory-demo-2-ctr
          image: polinux/stress
          resources:
              requests:
              memory: "50Mi"
          limits:
              memory: "100Mi"
        command: ["stress"]
        args: ["--vm", "1", "--vm-bytes", "250M", "--vm-hang", "1"]

In the args section of the configuration file, you can see that the Container will attempt to allocate 250 MiB of memory, which is well above the 100 MiB limit

* Create the Pod:

`kubectl apply -f https://k8s.io/examples/pods/resource/memory-request-limit-2.yaml --namespace=mem-example`


* View detailed information about the Pod:

`kubectl get pod memory-demo-2 --namespace=mem-example`


* Get a more detailed view of the Container status:

`kubectl get pod memory-demo-2 --output=yaml --namespace=mem-example`

The output shows that the Container was killed because it is out of memory (OOM):


* View detailed information about the Pod history:

`kubectl describe pod memory-demo-2 --namespace=mem-example`

The output shows that the Container is killed, restarted, killed again, restarted again, and so on:


`kubectl describe nodes`

The output includes a record of the Container being killed because of an out-of-memory condition:


* Delete your Pod:

`kubectl delete pod memory-demo-2 --namespace=mem-example`


***

## Specify a memory request that is too big for your Nodes

Memory requests and limits are associated with Containers, but it is useful to think of a Pod as having a memory request and limit. The memory request for the Pod is the sum of the memory requests for all the Containers in the Pod. Likewise, the memory limit for the Pod is the sum of the limits of all the Containers in the Pod.

Pod scheduling is based on requests. A Pod is scheduled to run on a Node only if the Node has enough available memory to satisfy the Pod’s memory request.

	apiVersion: v1
	kind: Pod
	metadata:
	  name: memory-demo-3
	  namespace: mem-example
	spec:
	  containers:
	  - name: memory-demo-3-ctr
		image: polinux/stress
		resources:
		  limits:
			memory: "1000Gi"
		  requests:
			memory: "1000Gi"
		command: ["stress"]
		args: ["--vm", "1", "--vm-bytes", "150M", "--vm-hang", "1"]


In this exercise, you create a Pod that has a memory request so big that it exceeds the capacity of any Node in your cluster. Here is the configuration file for a Pod that has one Container with a request for 1000 GiB of memory, which likely exceeds the capacity of any Node in your cluster.

* Create the Pod:

`kubectl apply -f https://k8s.io/examples/pods/resource/memory-request-limit-3.yaml --namespace=mem-example`

* View the Pod status

`kubectl get pod memory-demo-3 --namespace=mem-example`

The output shows that the Pod status is PENDING. That is, the Pod is not scheduled to run on any Node, and it will remain in the PENDING state indefinitely:

* View detailed information about the Pod, including events:

`kubectl describe pod memory-demo-3 --namespace=mem-example`

The output shows that the Container cannot be scheduled because of insufficient memory on the Nodes

Delete your Pod:

`kubectl delete pod memory-demo-3 --namespace=mem-example`

***

### If you do not specify a memory limit

If you do not specify a memory limit for a Container, one of the following situations applies:

* The Container has no upper bound on the amount of memory it uses. The Container could use all of the memory available on the Node where it is running which in turn could invoke the OOM Killer. Further, in case of an OOM Kill, a container with no resource limits will have a greater chance of being killed.

* The Container is running in a namespace that has a default memory limit, and the Container is automatically assigned the default limit. Cluster administrators can use a LimitRange to specify a default value for the memory limit.


### Clean up

`kubectl delete namespace mem-example`

