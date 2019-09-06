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



