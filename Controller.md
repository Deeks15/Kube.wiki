### What is Controller

* **Controllers are control loops that watch the state of your cluster, then make or request changes where needed.**
* **Each controller tries to move the current cluster state closer to the desired state.**
* **Kubernetes, a controller will send messages to the API server that have useful side effects.**

_**Different types of controllers**_

* **Replica Set**
* **Replication Controller**
* **Deployments**
* **StatefulSet**
* **DameonSet**


***

### Replica Set

A ReplicaSet is defined with fields, including a selector that specifies how to identify Pods it can acquire, a number of replicas indicating how many Pods it should be maintaining, and a pod template specifying the data of new Pods it should create to meet the number of replicas criteria.


_A ReplicaSet ensures that a specified number of pod replicas are running at any given time. However, a Deployment is a higher-level concept that manages ReplicaSets and provides declarative updates to Pods along with a lot of other useful features. Therefore, we recommend using Deployments instead of directly using ReplicaSets, unless you require custom update orchestration or don’t require updates at all._

_This actually means that you may never need to manipulate ReplicaSet objects: use a Deployment instead, and define your application in the spec section._


	apiVersion: apps/v1
	kind: ReplicaSet
	metadata:
	  name: frontend
	  labels:
		app: guestbook
		tier: frontend
	spec:
	  # modify replicas according to your case
	  replicas: 3
	  selector:
		matchLabels:
		  tier: frontend
	  template:
		metadata:
		  labels:
			tier: frontend
		spec:
		  containers:
		  - name: php-redis
			image: gcr.io/google_samples/gb-frontend:v3


Create the defined ReplicaSet

`kubectl apply -f https://kubernetes.io/examples/controllers/frontend.yaml`


Get the current ReplicaSets deployed

`kubectl get rs`

Describe the replica set

`kubectl describe rs/frontend`

Check the pods

`kubectl get Pods`