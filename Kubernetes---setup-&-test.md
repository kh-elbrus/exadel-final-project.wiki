# Deployment process 

![Banner](https://tech.kakao.com/wp-content/uploads/2022/01/cover.png)

### Kubernetes

Kubernetes is a portable, extensible, open-source platform for managing containerized workloads and services, that facilitates both declarative configuration and automation. It has a large, rapidly growing ecosystem. Kubernetes services, support, and tools are widely available.

Useful resources:

- [Official Documentation](https://kubernetes.io/docs/home/)
- [Cheat Sheet](https://kubernetes.io/ru/docs/reference/kubectl/cheatsheet/)

Good articles:

- [Learn the Kubernetes Key Concepts in 10 Minutes](https://omerio.com/2015/12/18/learn-the-kubernetes-key-concepts-in-10-minutes/)
- [Kubernetes: Are you Ready to Manage your Infrastructure like Google?](https://www.jetstack.io/blog/k8s-getting-started-part1/)
- [An Intro to Google's Kubernetes and How to Use It](https://www.ctl.io/developers/blog/post/what-is-kubernetes-and-how-to-use-it/)
- [Kubernetes: The Future of Cloud Hosting](https://github.com/meteorhacks/meteorhacks.github.io/blob/master/_posts/2015-04-22-learn-kubernetes-the-future-of-the-cloud.md)
- [Application Containers: Kubernetes and Docker from Scratch](https://keithtenzer.com/containers/application-containers-kubernetes-and-docker-from-scratch/)
- [Kubernetes 101: Pods, Nodes, Containers, and Clusters](https://medium.com/google-cloud/kubernetes-101-pods-nodes-containers-and-clusters-c1509e409e16)
 
K8s awesome:

- [Awesome-k8s-resources](https://github.com/tomhuang12/awesome-k8s-resources)

### Setupping Azure Kubernetes Service

1. On the Azure portal menu or from the Home page, select Create a resource.

2. Select Containers > Kubernetes Service.

![image](https://user-images.githubusercontent.com/32587640/161370710-efed1293-2380-421b-b5a8-8bc686c05d32.png)

3. On the Basics page, configure the following options:

Project details:

- Select an Azure Subscription - `Azure for Students`.
- Select or create an Azure Resource group, such as `AKS_RG`.

Cluster details:

- Ensure the the Preset configuration is `Dev/Test($)`.
- Enter a Kubernetes cluster name, such as `kube_master`.
- Select a Region and Kubernetes version for the AKS cluster.

Primary node pool:

- Leave the default values selected.

![image](https://user-images.githubusercontent.com/32587640/161370893-17c448f6-bd08-478f-ada2-878e7581d0a8.png)

4. Select Next: Node pools when complete.

5. Keep the default Node pools options.

6. Networking section 

![image](https://user-images.githubusercontent.com/32587640/161370954-857cc7b7-5fd1-42df-8392-d49e0c3147bb.png)

7. Click Review + create and then Create when validation completes.

It takes a few minutes to create the AKS cluster. 

### Integration k8s to vscode

1. Download necessary vscode plugins/extensions

Kubernetes:

![image](https://user-images.githubusercontent.com/32587640/161371074-7546eb44-8a98-4f94-b76f-48d4c3004fd3.png)

Kubernetes Support:

![image](https://user-images.githubusercontent.com/32587640/161371121-b4eb58a6-f723-44e9-8bcc-926196bfeabd.png)

Kubernetes Templates:

![image](https://user-images.githubusercontent.com/32587640/161371096-a8d4fe2f-7796-4a1d-b666-b98e60fbd00a.png)

2. Go to the Azure AKS Web Panel, execute a shell and run command:

```sh
az aks get-credentials --resource-group AKS_RG --name kube_master
```

3. Download kubernetes config

![image](https://user-images.githubusercontent.com/32587640/161371231-777f8d5a-147d-44e1-ae73-ec36bff1c65c.png)

4. Setup kube config in vscode 

![image](https://user-images.githubusercontent.com/32587640/161371282-a4fbc2a1-10c3-457e-9d15-90b6401bfc0d.png)

5. Result 

![image](https://user-images.githubusercontent.com/32587640/161371428-31ae2178-6202-473c-8863-9c2e75c10389.png)






