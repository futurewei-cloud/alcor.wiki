## Mizar-MP Open Source Plan (target: Jan. 15, 2020)

- E2E deployment pipeline
   - Deployment scripts (ACA/Mizar + kafka + mini controller)
   - Detailed instructions
- Code prepared for open source
  - Code clean up
  - License statements
  - Code coverage
- Compatibility
  - Alcor integrated with K8S
     - Support namespace parameter for port-host binding (API, controller, message format, ACA)
     - Network stack setup in AWS VMs and integration testing with K8s
     - Controller onboarded to K8S
     - Deletion of ports on ACA
     - Dynamic ip allocation through ip allocator
- Monitoring
  - Show NetData health data of agents and controllers
- Architecture design
  - Key system flows
  - Controller subsystem
  - Control agent subsystem (add architectural diagram)
  - Finalize communication protocol with Alkaid
  - API Design

## Alcor Open Source Plan (post Jan. 15, 2020)

* Controller services break-down
  - Management services (VPC manager, mac allocator, ip allocator, dns manager etc.)
  - Infrastructure services (node manager, switch/router manager, gs programming manager etc.)
  - Cache/Database services
* Controller onboarded to Istio/Envoy
* Architecture design
  - Key innovation on host agent (compared to Neutron L2/L3 Agents)
  - Multipass control logic
  - Rescue path (more details)
  - Network monitoring (Prometheus + Grafana)
* Feature design & development
  - Deletion of VPC/Subnet/Endpoints
  - Security group
  - ACL
  - Routing table
  - QoS
  - Load balancer
  - Resource tagging framework
  - IP Tagging
  - Service Tagging
  - Dual stack for IPv4/v6
* Monitoring
  - NetData + Prometheus + Grafana
* Integration and Deployment
  - Refactor deployment pipeline + ACA on physical host
  - Update deployment
  - Controller grey release
  - Integration with Alkaid
* Compatibility
  - OVS support 
  - CNI plugin for Alcor
  - OpenStack plugin