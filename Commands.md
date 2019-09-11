## Kubectl commands

![](https://github.com/Deeks15/Kube/blob/master/images/kubectl.png)

## Interacting with nodes and cluster
	kubectl cordon my-node                                                # Mark my-node as unschedulable
	kubectl drain my-node                                                 # Drain my-node in preparation for maintenance
	kubectl uncordon my-node                                              # Mark my-node as schedulable
	kubectl top node my-node                                              # Show metrics for a given node
	kubectl cluster-info                                                  # Display addresses of the master and services
	kubectl cluster-info dump                                             # Dump current cluster state to stdout
	kubectl cluster-info dump --output-directory=/path/to/cluster-state   # Dump current cluster state to /path/to/cluster-state


## Interacting with running Pods
	kubectl logs my-pod                                 # dump pod logs (stdout)
	kubectl logs -l name=myLabel                        # dump pod logs, with label name=myLabel (stdout)
	kubectl logs my-pod --previous                      # dump pod logs (stdout) for a previous instantiation of a container
	kubectl logs my-pod -c my-container                 # dump pod container logs (stdout, multi-container case)
	kubectl logs -l name=myLabel -c my-container        # dump pod logs, with label name=myLabel (stdout)
	kubectl logs my-pod -c my-container --previous      # dump pod container logs (stdout, multi-container case) for a previous instantiation of a container
	kubectl logs -f my-pod                              # stream pod logs (stdout)
	kubectl logs -f my-pod -c my-container              # stream pod container logs (stdout, multi-container case)
	kubectl logs -f -l name=myLabel --all-containers    # stream all pods logs with label name=myLabel (stdout)
	kubectl run -i --tty busybox --image=busybox -- sh  # Run pod as interactive shell
	kubectl attach my-pod -i                            # Attach to Running Container
	kubectl port-forward my-pod 5000:6000               # Listen on port 5000 on the local machine and forward to port 6000 on my-pod
	kubectl exec my-pod -- ls /                         # Run command in existing pod (1 container case)
	kubectl exec my-pod -c my-container -- ls /         # Run command in existing pod (multi-container case)
	kubectl top pod POD_NAME --containers               # Show metrics for a given pod and its containers

## Viewing, Finding Resources
	# Get commands with basic output
	kubectl get services                          # List all services in the namespace
	kubectl get pods --all-namespaces             # List all pods in all namespaces
	kubectl get pods -o wide                      # List all pods in the namespace, with more details
	kubectl get deployment my-dep                 # List a particular deployment
	kubectl get pods --include-uninitialized      # List all pods in the namespace, including uninitialized ones
	kubectl get pod my-pod -o yaml                # Get a pod's YAML
	kubectl get pod my-pod -o yaml --export       # Get a pod's YAML without cluster specific information

	# Describe commands with verbose output
	kubectl describe nodes my-node
	kubectl describe pods my-pod

	kubectl get services --sort-by=.metadata.name # List Services Sorted by Name

	# List pods Sorted by Restart Count
	kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'

	# List pods in test namespace sorted by capacity 

	kubectl get pods -n test --sort-by=.spec.capacity.storage  

	# Get the version label of all pods with label app=cassandra
	kubectl get pods --selector=app=cassandra -o \
	  jsonpath='{.items[*].metadata.labels.version}'

	# Get all worker nodes (use a selector to exclude results that have a label
	# named 'node-role.kubernetes.io/master')
	kubectl get node --selector='!node-role.kubernetes.io/master'

	# Get all running pods in the namespace
	kubectl get pods --field-selector=status.phase=Running

	# Get ExternalIPs of all nodes
	kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="ExternalIP")].address}'

	# List Names of Pods that belong to Particular RC
	# "jq" command useful for transformations that are too complex for jsonpath, it can be found at https://stedolan.github.io/jq/
	sel=${$(kubectl get rc my-rc --output=json | jq -j '.spec.selector | to_entries | .[] | "\(.key)=\(.value),"')%?}
	echo $(kubectl get pods --selector=$sel --output=jsonpath={.items..metadata.name})

	# Show labels for all pods (or any other Kubernetes object that supports labelling)
	# Also uses "jq"
	for item in $( kubectl get pod --output=name); do printf "Labels for %s\n" "$item" | grep --color -E '[^/]+$' && kubectl get "$item" --output=json | jq -r -S '.metadata.labels | to_entries | .[] | " \(.key)=\(.value)"' 2>/dev/null; printf "\n"; done

	# Or this command can be used as well to get all the labels associated with pods
	kubectl get pods --show-labels

	# Check which nodes are ready
	JSONPATH='{range .items[*]}{@.metadata.name}:{range @.status.conditions[*]}{@.type}={@.status};{end}{end}' \
	 && kubectl get nodes -o jsonpath="$JSONPATH" | grep "Ready=True"

	# List all Secrets currently in use by a pod
	kubectl get pods -o json | jq '.items[].spec.containers[].env[]?.valueFrom.secretKeyRef.name' | grep -v null | sort | uniq

	# List Events sorted by timestamp
	kubectl get events --sort-by=.metadata.creationTimestamp

## Creating Objects
	kubectl apply -f ./my-manifest.yaml           # create resource(s)
	kubectl apply -f ./my1.yaml -f ./my2.yaml     # create from multiple files
	kubectl apply -f ./dir                        # create resource(s) in all manifest files in dir
	kubectl apply -f https://git.io/vPieo         # create resource(s) from url
	kubectl create deployment nginx --image=nginx  # start a single instance of nginx
	kubectl explain pods,svc                       # get the documentation for pod and svc manifests

	# Create multiple YAML objects from stdin
	cat <<EOF | kubectl apply -f -
	apiVersion: v1
	kind: Pod
	metadata:
	  name: busybox-sleep
	spec:
	  containers:
	  - name: busybox
		image: busybox
		args:
		- sleep
		- "1000000"
	---
	apiVersion: v1
	kind: Pod
	metadata:
	  name: busybox-sleep-less
	spec:
	  containers:
	  - name: busybox
		image: busybox
		args:
		- sleep
		- "1000"
	EOF

	# Create a secret with several keys
	cat <<EOF | kubectl apply -f -
	apiVersion: v1
	kind: Secret
	metadata:
	  name: mysecret
	type: Opaque
	data:
	  password: $(echo -n "s33msi4" | base64 -w0)
	  username: $(echo -n "jane" | base64 -w0)
	EOF

## Deleting Resources
	kubectl delete -f ./pod.json                                              # Delete a pod using the type and name specified in pod.json
	kubectl delete pod,service baz foo                                        # Delete pods and services with same names "baz" and "foo"
	kubectl delete pods,services -l name=myLabel                              # Delete pods and services with label name=myLabel
	kubectl delete pods,services -l name=myLabel --include-uninitialized      # Delete pods and services, including uninitialized ones, with label name=myLabel
	kubectl -n my-ns delete po,svc --all                                      # Delete all pods and services, including uninitialized ones, in namespace my-ns,
	# Delete all pods matching the awk pattern1 or pattern2
	kubectl get pods  -n mynamespace --no-headers=true | awk '/pattern1|pattern2/{print $1}' | xargs  kubectl delete -n mynamespace pod



## Formatting output
	Output format				Description
	-o=custom-columns=<spec>		Print a table using a comma separated list of custom columns
	-o=custom-columns-file=<filename>	Print a table using the custom columns template in the <filename> file
	-o=json					Output a JSON formatted API object
	-o=jsonpath=<template>			Print the fields defined in a jsonpath expression
	-o=jsonpath-file=<filename>		Print the fields defined by the jsonpath expression in the <filename> file
	-o=name					Print only the resource name and nothing else
	-o=wide					Output in the plain-text format with any additional information, and for pods, the node name is included
	-o=yaml					Output a YAML formatted API object


## kubectl [flags]

	--alsologtostderr				log to standard error as well as files
	--application-metrics-count-limit int   	Max number of application metrics to store (per container) Default: 100
	--cache-dir string     				Default HTTP cache directory Default: "/home/tengqm/.kube/http-cache"
	--certificate-authority string			Path to a cert file for the certificate authority
	--client-certificate string			Path to a client certificate file for TLS
	--client-key string				Path to a client key file for TLS
	--cluster string				The name of the kubeconfig cluster to use
	--containerd string     			containerd endpoint Default: "unix:///var/run/containerd.sock"
	--context string				The name of the kubeconfig context to use
	--default-not-ready-toleration-seconds int      Indicates the tolerationSeconds of the toleration for notReady:NoExecute that is added by default to every pod that does not already have such a toleration.    Default: 300
	--default-unreachable-toleration-seconds int    Indicates the tolerationSeconds of the toleration for unreachable:NoExecute that is added by default to every pod that does not already have such a toleration.  Default: 300
	--docker string     				docker endpoint Default: "unix:///var/run/docker.sock"
	--docker-env-metadata-whitelist string		a comma-separated list of environment variable keys that needs to be collected for docker containers
	--docker-only					Only report docker containers in addition to root stats
	--docker-tls					use TLS to connect to docker
	--docker-tls-ca string     			path to trusted CA Default: "ca.pem"
	--docker-tls-cert string     			path to client certificate Default: "cert.pem"
	--docker-tls-key string     			path to private key Default: "key.pem"
	--kubeconfig string				Path to the kubeconfig file to use for CLI requests.
	--log-backtrace-at traceLocation     		when logging hits line file:N, emit a stack trace Default: :0
	--log-dir string				If non-empty, write log files in this directory
	--log-file string				If non-empty, use this log file
	--log-flush-frequency duration     		Maximum number of seconds between log flushes Default: 5s
	--logtostderr     				log to standard error instead of files Default: true
	-n, --namespace string				If present, the namespace scope for this CLI request
	--password string				Password for basic authentication to the API server
	--profile string     				Name of profile to capture. One of (none|cpu|heap|goroutine|threadcreate|block|mutex) Default: "none"
	--profile-output string     			Name of the file to write the profile to Default: "profile.pprof"
	--request-timeout string     			The length of time to wait before giving up on a single server request. Non-zero values should contain a corresponding time unit (e.g. 1s, 2m, 3h). A value of zero means don't timeout requests. Default: "0"
	-s, --server string				The address and port of the Kubernetes API server
	--skip-headers					If true, avoid header prefixes in the log messages
	--stderrthreshold severity    			logs at or above this threshold go to stderr  Default: 2
	--storage-driver-buffer-duration duration       Writes in the storage driver will be buffered for this duration, and committed to the non memory backends as a single transaction   Default: 1m0s
	--user string					The name of the kubeconfig user to use
	--username string				Username for basic authentication to the API server
	-v, --v Level					Number for the log level verbosity
	--version version[=true]			Print version information and quit

