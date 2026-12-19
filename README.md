<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Distributed Edge Cloud — Edge Cloud Infrastructure, Serverless Runtimes & Edge Kubernetes" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Edge%20Cloud-2026-0ea5e9?style=flat-square" alt="Edge Cloud 2026" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome Distributed Edge Cloud

> **Curated List of Top Distributed Edge Cloud Platforms, Edge Serverless Runtimes, Edge Kubernetes Orchestration, Micro-Datacenter Stacks & Edge-to-Core Messaging**  
> *Last updated: December 2026*

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** in the **Distributed Edge Cloud** ecosystem. These platforms push cloud compute, container orchestration, V8/WebAssembly serverless runtimes, local storage, and Anycast networking out of centralized hyperscale regions to the network edge—spanning telecom 5G towers, retail/factory sites, metro micro-datacenters, and global CDN PoPs for single-digit millisecond latency, data sovereignty, and bandwidth optimization.

Ideal for **edge architects**, **cloud-native developers**, **telecom/IoT engineers**, and **SREs** building low-latency distributed systems.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [📄 Disclaimer](#-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Market Size:** The global **distributed cloud** market is estimated at **$6.1B–$9.1B in 2026** (growing at ~17%–23% CAGR), while the broader **edge cloud infrastructure** market exceeds **$46.7B+** as enterprises scale edge AI inferencing, 5G Multi-Access Edge Computing (MEC), and sovereign workloads.
- **Market Structure:** The sector is **moderately concentrated** at the hyperscale and global CDN tiers—where Amazon (AWS), Alphabet (Google), Microsoft, Oracle, Akamai, and Cloudflare capture the majority of enterprise spend—while remaining **fragmented** across specialized edge-native, telecom MEC, and micro-datacenter niches.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Outposts & AWS Wavelength](https://amazon.com)** | Fully managed AWS hardware and infrastructure extending native AWS compute, storage, and container services to on-premises facilities and 5G telecom carrier networks. | Outposts: 3-year term commitment (hardware/capacity lease); Wavelength: On-demand EC2/EBS rates at a premium over standard AWS Regions | No free tier or free trial for Outposts/Wavelength; standard AWS Free Tier (12-month / Always Free) applies only to public AWS Regions | **$716.92B** (Amazon 2025 revenue) |
| **[Google Distributed Cloud (Edge & Hosted)](https://google.com)** | Portfolio of managed software and hardware extending Google Cloud and GKE to retail stores, factory floors, telecom edge sites, and air-gapped sovereign environments. | Custom enterprise quote (multi-year hardware/software commitment) | No free tier or trial for GDC Edge/Hosted; standard GCP $300 90-day trial credit applies only to multi-tenant public cloud | **$402.84B** (Alphabet 2025 revenue) |
| **[Microsoft Azure Stack Edge & Azure Local](https://microsoft.com)** | Cloud-managed, ruggedized edge computing appliances with hardware GPU acceleration designed for local Kubernetes execution, AI inference, and edge-to-cloud data preprocessing. | Azure Local: Monthly per-physical-core service fee; Stack Edge: Hardware-as-a-Service (HaaS) monthly subscription + Azure consumption | Azure Local: **60-day free trial** for host software & Windows Server guest subscriptions (waivable via Azure Hybrid Benefit); Stack Edge: No free appliance tier | **$331.84B** (Microsoft FY2026 revenue) |
| **[Oracle Compute Cloud@Customer & Roving Edge](https://oracle.com)** | Rack-scale and ruggedized distributed edge cloud infrastructure bringing Oracle Cloud Infrastructure (OCI) compute, storage, and networking directly into customer datacenters and edge locations. | Roving Edge: Daily device lease rate (requires Annual Commitment / Funded Allocation); Cloud@Customer: Enterprise subscription | No free tier for physical edge/on-prem hardware; OCI Always Free & 30-day $300 trial apply only to public OCI regions | **$67.36B** (Oracle FY2026 revenue) |
| **[Akamai Connected Cloud](https://akamai.com)** | Massively distributed cloud and edge platform uniting core compute regions with thousands of global edge Points of Presence (PoPs) for ultra-low-latency application delivery. | **$5/month** (Shared CPU Nanode 1 GB plan) | **$100 free credit** valid for **60 days** (new accounts; requires payment method verification; excludes GPU plans) | **$4.21B** (Akamai 2025 revenue) |
| **[Cloudflare Workers](https://cloudflare.com)** | Global serverless edge compute platform executing JavaScript, TypeScript, Python, and WebAssembly inside lightweight V8 isolates across 300+ cities with zero cold starts. | **$5/month** (Workers Paid plan: 10M requests/month, 30M CPU ms) | **Free forever:** 100,000 requests/day, 10 ms CPU time/invocation, 128 MB memory, up to 100 Worker scripts | **$2.17B** (Cloudflare 2025 revenue) |
| **[Fastly Compute](https://fastly.com)** | WebAssembly-based serverless edge computing environment running compiled Rust, Go, JavaScript, and C++ workloads across Fastly's high-speed global edge network. | Pay-as-you-go above free monthly allowances (region-dependent rates) | **Free forever:** 10M Compute requests/month, 1M CDN requests/month, 100 GB CDN bandwidth/month, 50 ms CPU time/execution | **$624.0M** (Fastly 2025 revenue) |
| **[Vapor IO (Kinetic Grid)](https://vapor.io)** | Distributed edge colocation and interconnection platform deploying micro-modular datacenters at the metro edge for 5G, autonomous systems, and low-latency cloud workloads. | Custom enterprise MSA / partner consumption pricing | No public free tier or self-serve trial; enterprise sales quote required | **~$360M** valuation (~$4.6M est. annual revenue) |
| **[Section.io (Edge Compute Platform)](https://section.io)** | Developer-centric edge orchestration platform enabling teams to deploy Docker containers and reverse-proxy workloads across globally distributed PoPs dynamically. | Tiered standard/enterprise plans (hundreds of $/month) | **Free forever:** 1 Free Project per account (no SLAs or support; non-production/testing) | **Acquired by Webscale** (Oct 2023; ~$23.7M total funding) |
| **[StackPath (Edge Compute & Delivery Architecture)](https://stackpath.com)** | Edge-focused cloud infrastructure model built around distributed edge VMs, containers, and Anycast traffic routing positioned close to end users. | Discontinued (ceased operations June 2024) | Discontinued (no active free tier or trial) | **$0** (Liquidated June 2024) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[K3s (Rancher / CNCF)](https://github.com/k3s-io/k3s)** [![GitHub_Stars](https://img.shields.io/github/stars/k3s-io/k3s?style=social&color=white)](https://github.com/k3s-io/k3s/stargazers)  
  Lightweight, CNCF-certified Kubernetes distribution packaged as a single <100MB binary with minimal memory footprint, purpose-built for edge servers, ARM boards, and remote sites.

- **[NATS Server](https://github.com/nats-io/nats-server)** [![GitHub_Stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white)](https://github.com/nats-io/nats-server/stargazers)  
  High-performance, cloud-native messaging system with JetStream persistence and leaf-node topologies ideal for edge-to-core communication and distributed microservices.

- **[EMQX](https://github.com/emqx/emqx)** [![GitHub_Stars](https://img.shields.io/github/stars/emqx/emqx?style=social&color=white)](https://github.com/emqx/emqx/stargazers)  
  Massively scalable, distributed MQTT broker for IoT and edge-to-cloud messaging, supporting millions of concurrent connections with low-latency data ingestion.

- **[Talos Linux (Sidero Labs)](https://github.com/siderolabs/talos)** [![GitHub_Stars](https://img.shields.io/github/stars/siderolabs/talos?style=social&color=white)](https://github.com/siderolabs/talos/stargazers)  
  Immutable, API-driven, minimal Linux operating system purpose-built for running Kubernetes securely across bare-metal edge clusters and remote datacenters.

- **[WasmEdge](https://github.com/WasmEdge/WasmEdge)** [![GitHub_Stars](https://img.shields.io/github/stars/WasmEdge/WasmEdge?style=social&color=white)](https://github.com/WasmEdge/WasmEdge/stargazers)  
  CNCF-hosted, lightweight, high-performance WebAssembly runtime optimized for edge computing, serverless functions, and AI inference workloads.

- **[workerd (Cloudflare)](https://github.com/cloudflare/workerd)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/workerd?style=social&color=white)](https://github.com/cloudflare/workerd/stargazers)  
  Open-source JavaScript/WebAssembly serverless runtime powering Cloudflare Workers, built on V8 isolates for ultra-fast cold starts at the edge.

- **[KubeEdge](https://github.com/kubeedge/kubeedge)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeedge/kubeedge?style=social&color=white)](https://github.com/kubeedge/kubeedge/stargazers)  
  CNCF graduated open-source edge computing platform extending native Kubernetes orchestration to edge nodes with autonomous offline operation and MQTT/device twin integration.

- **[Spin (Fermyon)](https://github.com/fermyon/spin)** [![GitHub_Stars](https://img.shields.io/github/stars/fermyon/spin?style=social&color=white)](https://github.com/fermyon/spin/stargazers)  
  Open-source developer framework for building and running event-driven WebAssembly microservices and serverless applications at the edge.

- **[Eclipse Zenoh](https://github.com/eclipse-zenoh/zenoh)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-zenoh/zenoh?style=social&color=white)](https://github.com/eclipse-zenoh/zenoh/stargazers)  
  Zero-overhead pub/sub, store/query, and compute protocol unifying data in motion, data at rest, and edge-to-cloud computations.

- **[OpenYurt](https://github.com/openyurtio/openyurt)** [![GitHub_Stars](https://img.shields.io/github/stars/openyurtio/openyurt?style=social&color=white)](https://github.com/openyurtio/openyurt/stargazers)  
  CNCF open-source edge computing framework originally created at Alibaba that turns standard upstream Kubernetes clusters into distributed cloud-edge architectures with node autonomy.

- **[Kairos](https://github.com/kairos-io/kairos)** [![GitHub_Stars](https://img.shields.io/github/stars/kairos-io/kairos?style=social&color=white)](https://github.com/kairos-io/kairos/stargazers)  
  CNCF immutable Linux meta-distribution for edge Kubernetes, enabling P2P mesh clustering, zero-touch provisioning, and declarative OS upgrades.

- **[Akri](https://github.com/project-akri/akri)** [![GitHub_Stars](https://img.shields.io/github/stars/project-akri/akri?style=social&color=white)](https://github.com/project-akri/akri/stargazers)  
  CNCF Kubernetes Resource Interface that dynamically discovers and exposes leaf devices (IP cameras, USB sensors, OPC UA) as schedulable resources at the edge.

- **[MicroShift (Red Hat)](https://github.com/openshift/microshift)** [![GitHub_Stars](https://img.shields.io/github/stars/openshift/microshift?style=social&color=white)](https://github.com/openshift/microshift/stargazers)  
  Lightweight open-source Kubernetes distribution tailored for small-form-factor edge devices and field-deployed compute nodes with minimal resource overhead.

- **[EVE-OS (LF Edge)](https://github.com/lf-edge/eve)** [![GitHub_Stars](https://img.shields.io/github/stars/lf-edge/eve?style=social&color=white)](https://github.com/lf-edge/eve/stargazers)  
  Linux Foundation Edge bare-metal hypervisor and container runtime OS featuring zero-touch provisioning, measured boot, remote management, and resilience over intermittent networks.

- **[Eclipse Kanto](https://github.com/eclipse-kanto/kanto)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-kanto/kanto?style=social&color=white)](https://github.com/eclipse-kanto/kanto/stargazers)  
  Modular IoT edge software stack providing container management, digital twins, and cloud connectivity for resource-constrained edge devices.

---

## 🤝 How to Contribute

Contributions are welcome! 🎉 Please open a Pull Request to add or update entries:
- Keep descriptions factual and concise.
- Link to official websites or GitHub repositories.
- For SaaS platforms, include specific starting pricing, free tier/trial limits, and company revenue/valuation.
- For Open-Source projects, include the GitHub Stars_Badge (`style=social&color=white`) linking to `/stargazers` and place it in descending order of stars.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Distributed-Edge-Cloud&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Distributed-Edge-Cloud&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Distributed Edge Cloud**! 🙏 If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own edge cloud stack
- 📢 **Share** it with your team and community
- ☕ **Buy me a coffee / Sponsor** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## 📄 Disclaimer

All product names, logos, and brands are property of their respective owners. Pricing, free tier limits, and revenue/valuation figures are compiled from public sources as of December 2026 and are subject to change.
