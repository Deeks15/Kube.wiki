### What is Controller

* Controllers are control loops that watch the state of your cluster, then make or request changes where needed.
* Each controller tries to move the current cluster state closer to the desired state.
* Kubernetes, a controller will send messages to the API server that have useful side effects.

_**Different types of controllers**_

* **Replication Controller**
* **Replica Set**
* **Deployments**
* **StatefulSet**
* **DameonSet**


***

### Replication Controller

The Replication Controller is the original form of replication in Kubernetes.  It’s being replaced by Replica Sets, but it’s still in wide use, so it’s worth understanding what it is and how it works.

A ReplicationController ensures that a specified number of pod replicas are running at any one time. In other words, a ReplicationController makes sure that a pod or a homogeneous set of pods is always up and available.


	apiVersion: v1
	kind: ReplicationController
	metadata:
	  name: nginx
	spec:
	  replicas: 3
	  selector:
		app: nginx
	  template:
		metadata:
		  name: nginx
		  labels:
			app: nginx
		spec:
		  containers:
		  - name: nginx
			image: nginx
			ports:
			- containerPort: 80


Create the defined Replication Controller

`kubectl apply -f https://k8s.io/examples/controllers/replication.yaml`

Describe the replication controller

`kubectl describe replicationcontrollers/nginx`


**Common usage patterns**

* Rescheduling
* Scaling
* Rolling updates
* Multiple release tracks
* Using ReplicationControllers with Services



***

### Replica Set

A ReplicaSet’s purpose is to maintain a stable set of replica Pods running at any given time. As such, it is often used to guarantee the availability of a specified number of identical Pods.

A ReplicaSet is defined with fields, 

* Selector that specifies how to identify Pods it can acquire, 
* A number of replicas indicating how many Pods it should be maintaining, and 
* A pod template specifying the data of new Pods it should create to meet the number of replicas criteria.


_A ReplicaSet ensures that a specified number of pod replicas are running at any given time. However, a Deployment is a higher-level concept that manages ReplicaSets and provides declarative updates to Pods along with a lot of other useful features. Therefore, we recommend using Deployments instead of directly using ReplicaSets, unless you require custom update orchestration or don’t require updates at all._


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



_**ReplicaSet is the next-generation ReplicationController that supports the new set-based label selector rather equity-based selectors . It’s mainly used by Deployment as a mechanism to orchestrate pod creation, deletion and updates.**_

_**Note that we recommend using Deployments instead of directly using Replica Sets, unless you require custom update orchestration or don’t require updates at all.**_



***

### Deployments

A Deployment provides declarative updates for Pods and ReplicaSets.

You describe a desired state in a Deployment, and the Deployment Controller changes the actual state to the desired state at a controlled rate. You can define Deployments to create new ReplicaSets, or to remove existing Deployments and adopt all their resources with new Deployments.


**Common usage patterns**

* Create a Deployment to rollout a ReplicaSet
* Declare the new state of the Pods 
* Rollback to an earlier Deployment revision 
* Scale up the Deployment to facilitate more load
* Pause the Deployment 
* Use the status of the Deployment 
* Clean up older ReplicaSets


_**Example**_

	apiVersion: apps/v1
	kind: Deployment
	metadata:
	  name: nginx-deployment
	  labels:
		app: nginx
	spec:
	  replicas: 3
	  selector:
		matchLabels:
		  app: nginx
	  template:
		metadata:
		  labels:
			app: nginx
		spec:
		  containers:
		  - name: nginx
			image: nginx:1.7.9
			ports:
			- containerPort: 80


Create the Deployment

`kubectl apply -f https://k8s.io/examples/controllers/nginx-deployment.yaml`

Get the deployment

`kubectl get deployments`


***

### StatefulSets


StatefulSet is the workload API object used to manage stateful applications.

Manages the deployment and scaling of a set of Pods, and **provides guarantees** about the **ordering and uniqueness** of these Pods.

Like a Deployment, a StatefulSet manages Pods that are based on an identical container spec. Unlike a Deployment, a **StatefulSet maintains a sticky identity for each of their Pods**. **These pods are created from the same spec, but are not interchangeable: each has a persistent identifier that it maintains across any rescheduling**

**Common usage patterns**

* Stable, unique network identifiers.
* Stable, persistent storage. 
* Ordered, graceful deployment and scaling.
* Ordered, automated rolling updates.


_**Components**_

* A Headless Service, named nginx, is used to control the network domain.
* The StatefulSet, named web, has a Spec that indicates that 3 replicas of the nginx container will be launched in unique Pods.
* The volumeClaimTemplates will provide stable storage using PersistentVolumes provisioned by a PersistentVolume Provisioner.


Example


	apiVersion: v1
	kind: Service
	metadata:
	  name: nginx
	  labels:
		app: nginx
	spec:
	  ports:
	  - port: 80
		name: web
	  clusterIP: None
	  selector:
		app: nginx
	---
	apiVersion: apps/v1
	kind: StatefulSet
	metadata:
	  name: web
	spec:
	  selector:
		matchLabels:
		  app: nginx # has to match .spec.template.metadata.labels
	  serviceName: "nginx"
	  replicas: 3 # by default is 1
	  template:
		metadata:
		  labels:
			app: nginx # has to match .spec.selector.matchLabels
		spec:
		  terminationGracePeriodSeconds: 10
		  containers:
		  - name: nginx
			image: k8s.gcr.io/nginx-slim:0.8
			ports:
			- containerPort: 80
			  name: web
			volumeMounts:
			- name: www
			  mountPath: /usr/share/nginx/html
	  volumeClaimTemplates:
	  - metadata:
		  name: www
		spec:
		  accessModes: [ "ReadWriteOnce" ]
		  storageClassName: "my-storage-class"
		  resources:
			requests:
			  storage: 1Gi



_**Deployment and Scaling Guarantees**_


* For a StatefulSet with N replicas, when Pods are being deployed, they are created sequentially, in order from {0..N-1}.
* When Pods are being deleted, they are terminated in reverse order, from {N-1..0}.
* Before a scaling operation is applied to a Pod, all of its predecessors must be Running and Ready.
* Before a Pod is terminated, all of its successors must be completely shutdown.


