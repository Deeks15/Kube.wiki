
### Kubernetes supports multiple virtual clusters backed by the same physical cluster. These virtual clusters are called namespaces.


Namespaces are intended for use in environments with many users spread across multiple teams, or projects. For clusters with a few to tens of users, you should not need to create or think about namespaces at all. Start using namespaces when you need the features they provide.

Namespaces provide a scope for names. Names of resources need to be unique within a namespace, but not across namespaces. Namespaces can not be nested inside one another and each Kubernetes resource can only be in one namespace.

Namespaces are a way to divide cluster resources between multiple users (via resource quota).

In future versions of Kubernetes, objects in the same namespace will have the same access control policies by default.

It is not necessary to use multiple namespaces just to separate slightly different resources, such as different versions of the same software: use labels to distinguish resources within the same namespace.

**Viewing namespaces**

   kubectl get namespace

**Setting the namespace for a request**

    kubectl run nginx --image=nginx --namespace=<insert-namespace-name-here>
    kubectl get pods --namespace=<insert-namespace-name-here>


**Setting the namespace preference**

    kubectl config set-context --current --namespace=<insert-namespace-name-here>
    # Validate it
    kubectl config view | grep namespace:



**Namespaces and DNS**

When you create a Service, it creates a corresponding DNS entry. This entry is of the form <**service-name>.<namespace-name>.svc.cluster.local**, which means that if a container just uses **<service-name>**, it will resolve to the service which is local to a namespace. This is useful for using the same configuration across multiple namespaces such as Development, Staging and Production. If you want to reach across namespaces, you need to use the fully qualified domain name (FQDN)

