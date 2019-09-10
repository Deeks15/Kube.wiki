A Pod is the basic execution unit of a Kubernetes application–the smallest and simplest unit in the Kubernetes object model that you create or deploy. 

A Pod represents processes running on your Cluster, it encapsulates -

* an application’s container (or, in some cases, multiple containers), 
* storage resources, 
* a unique network IP, and 
* options that govern how the container(s) should run. 

A Pod represents a unit of deployment: a single instance of an application in Kubernetes, which might consist of either a single container or a small number of containers that are tightly coupled and that share resources.

**Docker** is the most common container runtime used in a Kubernetes Pod, but Pods support other container runtimes as well

_**Pods in a Kubernetes cluster can be used in two main ways**_

* **Pods that run a single container**. 

The “one-container-per-Pod” model is the most common Kubernetes use case; in this case, you can think of a Pod as a wrapper around a single container, and Kubernetes manages the Pods rather than the containers directly.

* **Pods that run multiple containers that need to work together**.

A Pod might encapsulate an application composed of multiple co-located containers that are tightly coupled and need to share resources. These co-located containers might form a single cohesive unit of service–one container serving files from a shared volume to the public, while a separate “sidecar” container refreshes or updates those files. The Pod wraps these containers and storage resources together as a single manageable entity. 

![](https://d33wubrfki0l68.cloudfront.net/aecab1f649bc640ebef1f05581bfcc91a48038c4/728d6/images/docs/pod.svg)

Pods provide two kinds of shared resources for their constituent containers: networking and storage

* **Networking**
Each Pod is assigned a unique IP address. Every container in a Pod shares the network namespace, including the IP address and network ports. Containers inside a Pod can communicate with one another using **localhost**. When containers in a Pod communicate with entities outside the Pod, they must coordinate how they use the shared network resources (such as ports).

* **Storage**
A Pod can specify a set of shared storage Volumes . All containers in the Pod can access the shared volumes, allowing those containers to share data. Volumes also allow persistent data in a Pod to survive in case one of the containers within needs to be restarted. 

### Pod phase

A Pod’s status field is a PodStatus object, which has a phase field.



