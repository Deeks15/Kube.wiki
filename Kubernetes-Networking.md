
## Multi node cluster setup 
![](https://matthewpalmer.net/kubernetes-app-developer/articles/networking-overview.png)


## Communication between containers in the same pod

This happens via localhost and port numbers. Just like when you’re running multiple servers on your own laptop.
This is possible because containers in the same pod are in the same network namespace – they share networking resources.

### What is a network namespace?
It’s a collection of network interfaces (connections between two pieces of equipment on a network) and routing tables (instructions for where to send network packets).

Namespaces are helpful because you can have many network namespaces on the same virtual machine without collisions or interference.

There’s a secret container that runs on every pod in Kubernetes. This container’s #1 job is to keep the namespace open in case all the other containers on the pod die. It’s called the pause container.

So, each pod gets its own network namespace. Containers in the same pod are in the same network namespace. This is why you can talk between containers via localhost and why you need to watch out for port conflicts when you’ve got multiple containers in the same pod.

![](https://matthewpalmer.net/kubernetes-app-developer/articles/same-pod.gif)


## Pod to Pod communication on the same node

![](https://matthewpalmer.net/kubernetes-app-developer/articles/pods-on-node.gif)

## Pod to Pod communication on different nodes

![](https://matthewpalmer.net/kubernetes-app-developer/articles/node-to-node.gif)