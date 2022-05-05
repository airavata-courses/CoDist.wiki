This is how we deployed the current custos environment. We were tasked to deploy the [custos](https://github.com/apache/airavata-custos) system on Jetstream 2, after a long process of trying and a lot of painstaking networking issues, we came to the conclusion by talking to Isuru, that the whole system is tested to be deployed on Jetstream 1. So we switched to that.

### The issues that we faced on Jetstream 1:

- Dependency related to Kubernetes version
- Dependency on internal Kubernetes network eg: Calico
- Dependency on ingress
- Configuration problems
- We tried 7 different clusters with the combination of Rancher and BareMetal Kubernetes. 


## Custos Deployment on Jetstream 1

- Create two instances on Jetstream 1 with medium size
- Install Rancher on one of the instances.

For Rancher installation, please refer another of the team's [link](https://github.com/airavata-courses/terra/wiki/Installing-Rancher---Step--1)

After that, you need to install K8s cluster using this [link](https://github.com/airavata-courses/terra/wiki/Step-2:-Setting-up-Kubernetes-cluster-using-Rancher)