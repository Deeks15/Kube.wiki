_**Kubernetes supports multiple virtual clusters backed by the same physical cluster. These virtual clusters are called namespaces.**_

Namespaces are intended for use in environments with many users spread across multiple teams, or projects.

Namespaces provide a scope for names. Names of resources need to be unique within a namespace, but not across namespaces. Namespaces can not be nested inside one another and each Kubernetes resource can only be in one namespace
Namespaces are a way to divide cluster resources between multiple users


### Viewing namespaces

        kubectl get namespace

	NAME          STATUS    AGE
	default       Active    1d
	kube-system   Active    1d
	kube-public   Active    1d

Kubernetes starts with three initial namespaces:

* default The default namespace for objects with no other namespace
* kube-system The namespace for objects created by the Kubernetes system
* kube-public This namespace is created automatically and is readable by all users (including those not authenticated). This namespace is mostly reserved for cluster usage, in case that some resources should be visible and readable publicly throughout the whole cluster. The public aspect of this namespace is only a convention, not a requirement.


### Setting the namespace for a request

To set the namespace for a current request, use the --namespace flag.

	kubectl run nginx --image=nginx --namespace=<insert-namespace-name-here>
	kubectl get pods --namespace=<insert-namespace-name-here>


## Namespaces and DNS

When you create a Service, it creates a corresponding DNS entry. This entry is of the form 
       **<service-name>.<namespace-name>.svc.cluster.local**

which means that if a container just uses **<service-name>**, it will resolve to the service which is local to a namespace. This is useful for using the same configuration across multiple namespaces such as Development, Staging and Production

