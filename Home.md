# Kubernetes Architecture
![](https://user-images.githubusercontent.com/122353707/266823402-87d0676b-1ba4-42e3-b524-dbdaed1d2802.png)

1. Master Components  
* **Api Server**: Gateway to the cluster. Also acts as a gatekeeper for authentication (to make sure that only authorized requests get through the cluster)
* **Cloud Controller Manager**: Connects on-premise cluster to cloud
* **Controller Manager**: detects cluster state changes & recovers cluster state ASAP
* **Scheduler**: Selects appropriate node to create the pod. Note here that Scheduler just decides on which node to schedule. It is _kubelet_ that starts the pod.
* **ETCD**: Cluster Database (the cluster state that Controller manager checks & resources that Scheduler decides based on them are all stored in etcd)
2. Worker Components
* **kubelet**: used to deploy and start an object (like pod) on local nodes. 
* **Kube-proxy**: forwards requests from services to pods.               
            request -> service -> kube-proxy -> pod

***

# Terminology
* **Node**: Hosts that run Kubernetes applications
* **Containers**: Units of packaging
* **Pods**: Containers are not managed individually; instead, they are part of a larger object called a Pod. A Pod consists of one or more containers which share an IP address, access to storage and namespace.
* **Namespace**: Kubernetes uses namespaces to keep objects distinct from each other, for resource control and multi-tenant considerations.
* **Service**: Collection of pods exposed as an endpoint
* **Deployment**:  a deployment file can define the number of copies (or replicas, as they'r known in Kubernetes) of a given pod. Or a deployment can upgrade an existing pod to a new application version by updating the base container image.

***

# CRI (Container Runtime Interface)
CRI is an interface that k8s uses to talk to different container runtimes (docker, containerd, cri-o, ...). CRI is a set of tools that define what container runtime must implement & how it should be implemented to be pluggable to kubernetes as a container runtime.  
> Kubelet --> CRI --> Container Runtime  

Docker did not implement CRI rules. K8s added dockershim layer to support docker:  
> kubelet --> CRI --> dockershim --> Docker

***

# Kubernetes Installation
* components to install on both master & worker: 1. Container runtime 2. Kubelet 3. Kube-proxy
* components to install on master: api-server, scheduler, controller-manager, etcd (all master components are deployed as static pods)
* Certificates: we should generate a self-signed CA certificate for the whole cluster & sign all other component certificates with it.  
 
Regular pod scheduling : API Server gets request -> scheduler selects node -> kubelet schedules pods  
Static Pod Scheduling: kubelet directly schedules static pods (by watching a specific loc: “/etc/kubernetes/manifest”)  
 
_Note1_: kubelet (not controller manager) watches static pods & restarts if it fails  
_Note2_: you can easily identify static pods by their names (names are suffixed with the node hostname)  
_Note3_: Static pods are usually used for bootstrapping kubernetes itself. For example, kubeadm uses static pods to bring up control-plane components like api-server, controller-manager as static pods.  
  
## Kubeadm  
kubeadm is a command-line tool used for bootstrapping a best practice k8s cluster. For this purpose, we need to 1. install kubeadm on each node first, 2. then run $kubeadm init command (only once on one of the master nodes)  
_Note_: kubeadm does not install kubelet and kubectl for you.  
  
**Kubeadm init phases:**  
1. **Preflight**: 
* checks to validate the system state before making changes. 
* Also pulling images for setting up k8s cluster
2. **Certs**: 
* Create /etc/kubernetes/pki directory.
* generates a self-signed CA to setup identities for each component in the cluster.   
_Note_:  
apiserver.crt: used for others to connect and authenticate to apiserver.  
ca.crt: self-signed CA of kubernetes. (signs other certificates)  
/etc/kubernetes/pki/etcd: contains etcd certificates. Note that like ApiServer, etcd has its own CA.
3.  **Kubeconfig**: 
* Creates /etc/kubernetes dir (dir for config files).
* for every client that needs to talk to apiserver, kubeconfig file will be generated (just like admin user). Creates admin.conf( kubeconfig file for admin user), kubelet.conf, controller-manager.conf, scheduler.conf in /etc/kubernetes dir.
4.  **Kubelet-start**: 
* Creates /var/lib/kubelet/config.yaml folder
* Writes kubelet settings (to above folder) and (re)start kubelet. 
5.  **Control-plane**: 
* Creates manifest folder /etc/kubernetes/manifest for static pods.
* Creates static pod manifests. These pods will be scheduled by kubelet and will use kubeconfig files with certificates to talk to each other or apiserver.
6.  **Add-ons**:  
* Installs DNS Server (CoreDNS)
* Installs kube-proxy via apiserver

***
# Access Cluster after Configuration

