# Kubernetes Architecture
![](https://user-images.githubusercontent.com/122353707/266823402-87d0676b-1ba4-42e3-b524-dbdaed1d2802.png)

1. Master Components  
* **Api Server**: Gateway to the cluster. Also acts as a gatekeeper for authentication (to make sure that only authorized requests get through the cluster)
* **Cloud Controller Manager**: Connects on-premise cluster to cloud
* **Controller Manager**: detects cluster state changes & recovers cluster state ASAP
* **Scheduler**: Selects appropriate node to create the pod. Note here that Scheduler just decides on which node to schedule. It is **kubelet **that starts the pod.
* **ETCD**: Cluster Database (the cluster state that Controller manager checks & resources that Scheduler decides based on them r all stored in etcd)
2. Worker Components
* **kubelet**: used to deploy and start an object (like pod) on local nodes. 
* **Kube-proxy**: forwards requests from services to pods.               
      request -> service -> kube-proxy -> pod

***

# Terminology
* Node: Hosts that run Kubernetes applications
* Containers: Units of packaging
* Pods: Containers are not managed individually; instead, they are part of a larger object called a Pod. A Pod consists of one or more containers which share an IP address, access to storage and namespace.
* Namespace: Kubernetes uses namespaces to keep objects distinct from each other, for resource control and multi-tenant considerations.
* Service: Collection of pods exposed as an endpoint
* Deployment:  a deployment file can define the number of copies (or replicas, as they'r known in Kubernetes) of a given pod. Or a deployment can upgrade an existing pod to a new application version by updating the [base container image](https://www.techtarget.com/searchitoperations/tip/Optimize-Docker-images-for-improved-efficiency-and-security).

***

CRI (Container Runtime Interface): CRI is an interface that k8s uses to talk to different container runtimes (docker, containerd, cri-o, ...). CRI is a set of tools that define what container runtime must implement & how it should be implemented to be pluggable to kubernetes as a container runtime. 
Kubelet --> CRI --> Container Runtime
Docker did not implement CRI rules. K8s added dockershim layer to support docker:
kubelet --> CRI --> dockershim --> Docker