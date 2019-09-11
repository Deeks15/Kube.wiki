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


### Exceed a Container’s memory limit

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
