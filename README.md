# Awesome-Distributed-Edge-Cloud

# Top Distributed Edge Cloud Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Edge Cloud Infrastructure, Edge Serverless Runtimes, Edge Kubernetes Orchestration, Micro-Datacenter Stacks & Edge-to-Core Messaging*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Distributed Edge Cloud**. These platforms push cloud compute, container orchestration, V8/WebAssembly serverless runtimes, local storage, and Anycast networking out of centralized hyperscale regions to the network edge—spanning telecom 5G towers, retail/factory sites, metro micro-datacenters, and global CDN PoPs for single-digit millisecond latency and bandwidth optimization.

**Examples** include Oracle Compute Cloud@Customer, AWS Outposts, Azure Stack Edge, Google Distributed Cloud, Cloudflare Workers, Fastly Compute, Akamai Connected Cloud, Section.io, StackPath, and Vapor IO (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, edge Kubernetes frameworks (K3s, KubeEdge, OpenYurt, MicroShift), WebAssembly/V8 edge runtimes (workerd, Spin, WasmEdge), edge appliance OSs (Talos, Kairos, EVE-OS), and edge-to-cloud messaging — ideal for edge architects, cloud-native developers, telecom/IoT engineers, and SREs.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Compute Cloud@Customer & Roving Edge](https://oracle.com)**  
  Rack-scale and ruggedized distributed edge cloud infrastructure bringing Oracle Cloud Infrastructure (OCI) compute, storage, and networking directly into customer datacenters and edge locations.

- **[AWS Outposts & AWS Wavelength](https://amazon.com)**  
  Fully managed AWS hardware and infrastructure extending native AWS compute, storage, and container services to on-premises facilities and 5G telecom carrier networks.

- **[Microsoft Azure Stack Edge & Azure Local](https://microsoft.com)**  
  Cloud-managed, ruggedized edge computing appliances with hardware GPU acceleration designed for local Kubernetes execution, AI inference, and edge-to-cloud data preprocessing.

- **[Google Distributed Cloud (Edge & Hosted)](https://google.com)**  
  Portfolio of managed software and hardware extending Google Cloud and GKE to retail stores, factory floors, telecom edge sites, and air-gapped sovereign environments.

- **[Cloudflare Workers](https://cloudflare.com)**  
  Global serverless edge compute platform executing JavaScript, TypeScript, Python, and WebAssembly inside lightweight V8 isolates across 300+ cities with zero cold starts.

- **[Fastly Compute](https://fastly.com)**  
  WebAssembly-based serverless edge computing environment running compiled Rust, Go, JavaScript, and C++ workloads across Fastly's high-speed global edge network.

- **[Akamai Connected Cloud](https://akamai.com)**  
  Massively distributed cloud and edge platform uniting core compute regions with thousands of global edge Points of Presence (PoPs) for ultra-low-latency application delivery.

- **[Section.io (Edge Compute Platform)](https://section.io)**  
  Developer-centric edge orchestration platform enabling teams to deploy Docker containers and reverse-proxy workloads across globally distributed PoPs dynamically.

- **[StackPath (Edge Compute & Delivery Architecture)](https://stackpath.com)**  
  Edge-focused cloud infrastructure model built around distributed edge VMs, containers, and Anycast traffic routing positioned close to end users.

- **[Vapor IO (Kinetic Grid)](https://vapor.io)**  
  Distributed edge colocation and interconnection platform deploying micro-modular datacenters at the metro edge for 5G, autonomous systems, and low-latency cloud workloads.

## Open-Source GitHub Projects

- **[K3s (Rancher / CNCF)](https://github.com)**  
  Lightweight, CNCF-certified Kubernetes distribution packaged as a single <100MB binary with minimal memory footprint, purpose-built for edge servers, ARM boards, and remote sites.

- **[KubeEdge](https://github.com)**  
  CNCF graduated open-source edge computing platform extending native Kubernetes orchestration to edge nodes with autonomous offline operation and MQTT/device twin integration.

- **[OpenYurt](https://github.com)**  
  CNCF open-source edge computing framework originally created at Alibaba that turns standard upstream Kubernetes clusters into distributed cloud-edge architectures with node autonomy.

- **[MicroShift (Red Hat)](https://github.com)**  
  Lightweight open-source Kubernetes distribution tailored for small-form-factor edge devices and field-deployed compute nodes with minimal resource overhead.

- **[EVE-OS (LF Edge)](https://github.com)**  
  Linux Foundation Edge bare-metal hypervisor and container runtime OS featuring zero-touch provisioning, measured boot, remote management, and resilience over intermittent networks.

- **[Talos Linux](https://github.com)**  
  Modern, immutable, API-driven open-source Linux OS built specifically for distributed Kubernetes clusters—eliminating SSH access and configuration drift across edge fleets.

- **[Kairos](https://github.com)**  
  CNCF open-source immutable Linux meta-distribution transforming standard Linux flavors into bootable, P2P-mesh-capable edge Kubernetes nodes.

- **[workerd (Cloudflare Workers Runtime)](https://github.com)**  
  Open-source JavaScript and WebAssembly serverless edge runtime powering Cloudflare Workers, enabling developers to self-host isolate-based edge compute anywhere.

- **[Spin (Fermyon / CNCF)](https://github.com)**  
  Open-source framework for building and running ultra-fast, sub-millisecond cold-start WebAssembly microservices across distributed edge and cloud nodes.

- **[WasmEdge](https://github.com)**  
  CNCF lightweight, high-performance WebAssembly runtime optimized for cloud-native edge microservices, serverless functions, and local AI inference.

- **[wasmCloud](https://github.com)**  
  CNCF open-source distributed application runtime built on WebAssembly and NATS enabling portable actor workloads to run seamlessly across edge devices and multi-cloud regions.

- **[OpenFaaS](https://github.com)**  
  Open-source serverless functions platform making it effortless to deploy event-driven functions and microservices to edge Kubernetes clusters with auto-scaling.

- **[Harvester](https://github.com)**  
  Modern open-source Hyperconverged Infrastructure (HCI) platform built on Kubernetes, KubeVirt, and Longhorn for running VMs and containers on bare-metal edge servers.

- **[OpenStack](https://github.com)**  
  Comprehensive open-source IaaS cloud platform widely deployed in telecom NFV and distributed edge datacenters to provide private compute, storage, and virtual networking.

- **[StarlingX](https://opendev.org)**  
  Open-source, ultra-low-latency cloud infrastructure software stack combining OpenStack and Kubernetes for mission-critical edge, 5G, and industrial IoT deployments.

- **[NATS & JetStream](https://github.com)**  
  Ultra-lightweight open-source distributed messaging system supporting edge leaf nodes, global super-clusters, and store-and-forward JetStream replication across edge-to-cloud links.

- **[Eclipse Zenoh](https://github.com)**  
  Zero-overhead open-source pub/sub, storage, and query protocol written in Rust unifying data in motion and data at rest across microcontrollers, edge gateways, and cloud clusters.

- **[Akri](https://github.com)**  
  CNCF open-source Kubernetes resource interface that automatically discovers leaf IoT devices, IP cameras, and industrial sensors at the edge and exposes them to pods.

- **[Cilium (Cluster Mesh & eBPF Networking)](https://github.com)**  
  CNCF eBPF-based networking and security platform connecting distributed edge and core Kubernetes clusters into a unified, encrypted Layer 3 mesh with BGP routing.

- **[Firecracker (AWS)](https://github.com)**  
  Open-source virtualization technology built in Rust for launching lightweight, secure multi-tenant microVMs in milliseconds—ideal for dense edge compute nodes.

### Additional Strong Open-Source Options

- **[OpenHorizon (LF Edge)](https://github.com)** — Autonomous open-source edge management platform enabling zero-touch deployment and lifecycle updates for thousands of containerized edge nodes.
- **[k0s (Mirantis)](https://github.com)** — Zero-friction, single-binary open-source Kubernetes distribution engineered for edge appliances and multi-architecture (x86/ARM) clusters.
- **[MinIO](https://github.com)** — High-performance, Kubernetes-native open-source S3-compatible object storage supporting active-active edge-to-core bucket replication.
- **[Netmaker](https://github.com)** — Cloud-native open-source WireGuard mesh networking platform automating encrypted overlay tunnels across distributed edge sites and cloud VPCs.
- **[Zarf](https://github.com)** — Open-source DevSecOps packaging tool for deploying declarative Kubernetes applications onto bandwidth-constrained or air-gapped edge nodes.
