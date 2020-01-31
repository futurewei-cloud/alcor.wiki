## Select a Core Topic 
Cloud Networking & Edge

## Submission Type
Session Presentation (Typically 30-40 minutes in length)

## Audience Type
1. Developers
2. Architects
3. Business / Management
4. Network Operations / IT /Admins

## Audience Experience Level
Beginner

## Abstract Title
Transforming SDN in the Cloud-Native Era: A Learning Journey with K8s and Service Mesh

## Abstract
_Provide an abstract that briefly summarizes your proposal. This is the abstract that will be posted on the website schedule, so please ensure that it is in complete sentences (and not just bullet points) and that it is written in the third person (use your name instead of I)._

> The era of containers poses new scalability and performance challenges to a conventional Software-Defined Networking (SDN) design as its network control plane expects an unprecedented and exponential growth on resource provisioning rate and amount.

> In this talk, Liguang Xie and Eric Li will share their ongoing journey on leveraging a cloud-native approach to transform SDN architecture towards a more scalable and extensible design. They will discuss existing SDN challenges, and present a distributed micro-services architecture powered by Kubernetes and Istio. The architecture enables unified network management for VMs and containers with a uniform way to secure, connect, and monitor control plane micro-services, and fine-grained control of service-to-service communication. They will share a few design thoughts as well as preliminary results to demonstrate throughput and latency in the target customer scenarios.

## Audience
_Describe who the audience is and what you expect them to gain from your presentation._

> The main audience of the talk is developers and architects. The speakers would like to share with the community their learning of building a cloud-native SDN control plane in three-fold:

> 1. Introducing Alcor, an open-source SDN project powered by Kubernetes and Istio. Alcor leverages the latest SDN and container technologies to support network configuration and scale-out of millions of VMs and containers. It is built based on a distributed micro-services architecture with a uniform way to secure, connect, and monitor control plane micro-services, and fine-grained control of service-to-service communication including load balancing, retries, failovers, and rate limits.

> 2. Sharing their learning to improve system availability, throughput and latency. For example, they compare various messaging mechanisms and propose a control plane fast path for time-critical applications.

> 3. Discussing integration of Alcor with Kubernetes to offer scalable container network provisioning.