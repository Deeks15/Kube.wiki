
Kubernetes Objects are persistent entities in the Kubernetes system. Kubernetes uses these entities to represent the state of your cluster. 

Specifically, they can describe:

* What containerized applications are running (and on which nodes)
* The resources available to those applications
* The policies around how those applications behave, such as restart policies, upgrades, and fault-tolerance

A Kubernetes object is a “record of intent”–once you create the object, the Kubernetes system will constantly work to ensure that object exists. By creating an object, you’re effectively telling the Kubernetes system what you want your cluster’s workload to look like; this is your cluster’s desired state.

**The following are some of the Kubernetes Objects:**

![](https://github.com/Deeks15/Kube/blob/master/images/Objects.jpg)

### Object Spec and Status

Every Kubernetes object includes two nested object fields that govern the object’s configuration: 
* The object spec and 
* The object status. 

The spec, which you must provide, describes your desired state for the object–the characteristics that you want the object to have. 

The status describes the actual state of the object, and is supplied and updated by the Kubernetes system. At any given time, the Kubernetes Control Plane actively manages an object’s actual state to match the desired state you supplied.


For example, a Kubernetes Deployment is an object that can represent an application running on your cluster. When you create the Deployment, you might set the Deployment spec to specify that you want three replicas of the application to be running. The Kubernetes system reads the Deployment spec and starts three instances of your desired application–updating the status to match your spec. If any of those instances should fail (a status change), the Kubernetes system responds to the difference between spec and status by making a correction–in this case, starting a replacement instance.


**Here’s an example .yaml file that shows the required fields and object spec for a Kubernetes Deployment**

	apiVersion: apps/v1 # for versions before 1.9.0 use apps/v1beta2
	kind: Deployment
	metadata:
	  name: nginx-deployment
	spec:
	  selector:
		matchLabels:
		  app: nginx
	  replicas: 2 # tells deployment to run 2 pods matching the template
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

One way to create a Deployment using a .yaml file like the one above is to use the kubectl apply command in the kubectl command-line interface, passing the .yaml file as an argument

	kubectl apply -f https://k8s.io/examples/application/deployment.yaml --record


# Object Management

The **kubectl** command-line tool supports several different ways to create and manage Kubernetes objects

![](https://github.com/Deeks15/Kube/blob/master/images/Managment%20techniques.png)


### Imperative commands

When using imperative commands, a user operates directly on live objects in a cluster. The user provides operations to the kubectl command as arguments or flags.

This is the simplest way to get started or to run a one-off task in a cluster. Because this technique operates directly on live objects, it provides no history of previous configurations

**Examples**

Run an instance of the nginx container by creating a Deployment object:

    kubectl run nginx --image nginx

Do the same thing using a different syntax:

    kubectl create deployment nginx --image nginx


### Imperative object configuration

In imperative object configuration, the kubectl command specifies the operation (create, replace, etc.), optional flags and at least one file name. 

The file specified must contain a full definition of the object in YAML or JSON format

**Examples**

Create the objects defined in a configuration file:

    kubectl create -f nginx.yaml

Delete the objects defined in two configuration files:

    kubectl delete -f nginx.yaml -f redis.yaml

Update the objects defined in a configuration file by overwriting the live configuration:

    kubectl replace -f nginx.yaml


### Declarative object configuration

When using declarative object configuration, a user operates on object configuration files stored locally, however the user does not define the operations to be taken on the files. Create, update, and delete operations are automatically detected per-object by kubectl. 

This enables working on directories, where different operations might be needed for different objects.

**Examples**

Process all object configuration files in the **configs** directory, and create or patch the live objects. You can first **diff** to see what changes are going to be made, and then apply:

    kubectl diff -f configs/
    kubectl apply -f configs/

Recursively process directories:

    kubectl diff -R -f configs/
    kubectl apply -R -f configs/



