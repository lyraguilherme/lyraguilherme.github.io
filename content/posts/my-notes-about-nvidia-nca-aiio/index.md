---
title: 'My notes about NVIDIA NCA-AIIO'
date: 2026-11-29T08:45:00-03:00
draft: false
tags:
   - NVIDIA
   - AI Infrastructure
showTableOfContents: true
featureAlt: "NVIDIA NCA-AIIO: AI Infrastructure and Operations, with two GPU server racks"
summary: "My study notes for NVIDIA NCA-AIIO, from training and the NVIDIA software stack to the port math behind a DGX BasePOD and troubleshooting GPU workloads."
---

# Introduction

These are my personal study notes for the **NVIDIA-Certified Associate: AI Infrastructure and Operations (NCA-AIIO)** exam. I started with NVIDIA's fundamentals course, which gives a good overview. But when I got to the infrastructure section, I wanted something more concrete. For example, a QM9700 has 32 physical sockets. Why does the H100 BasePOD design stop at 16 nodes?

Coming from networking, I found it easier to start with the workload and follow the traffic. What are the GPUs exchanging? Where does the traffic go when I add another server? Which links carry it? That made it easier to understand where each NVIDIA technology fits.

> **_IMPORTANT:_** These are working notes, not a complete exam guide. The [official exam blueprint](https://www.nvidia.com/en-us/learn/certification/ai-infrastructure-operations-associate/#exam-preparation) is the checklist for what to study. It divides the exam into **Essential AI Knowledge (38%)**, **AI Infrastructure (40%)**, and **AI Operations (22%)**.

------

# AI Workloads and the NVIDIA Software Stack

## AI, Machine Learning, and Deep Learning

**Artificial intelligence (AI)** is the broad category. An AI system can use hand-written rules, but a **machine learning (ML)** model learns patterns from examples instead of relying on rules for every case. **Deep learning (DL)** is a subset of ML that uses neural networks with multiple layers to learn representations of the input. A decision tree trained on labeled data is ML, but it isn't deep learning.

This is easier to remember with use cases. A manufacturer can use sensor readings for **predictive maintenance** and camera feeds for **visual inspection**. Those are different problems even if both happen on the same factory floor. A retailer can use purchase history for **recommendations**, and a contact center can use **speech recognition** to turn calls into text.

More data and faster accelerators helped make larger models practical. Reusable frameworks and pre-trained models lowered the barrier for smaller teams. Instead of training a vision model from scratch, a team can reuse what it has already learned and **fine-tune** it on images of its own products. That's an example of **transfer learning**.

## CPU versus GPU

A **CPU** is good at general-purpose work, control flow, and tasks that don't have much parallelism. In a training server it can coordinate the workload and prepare the next batch. A **GPU** is designed for high-throughput parallel work, such as the matrix operations used in neural networks. The two complement each other. Adding GPUs doesn't help if the CPU or the storage path can't feed them.

**Key Concept:** GPU memory **capacity** tells you how much working data can fit. Memory **bandwidth** tells you how quickly it can be moved. Those are different bottlenecks. On a discrete GPU, the weights being used normally reside in device memory, not on the disk where the model artifact was stored.

## Training versus Inference

During **training**, the model makes a prediction, computes a loss, and uses backpropagation to calculate gradients. The optimizer then uses those gradients to update the weights. GPU memory has to hold more than the weights: activations, gradients, and optimizer state can all contribute to the memory footprint.

During **inference**, the model uses its existing weights to produce a result. There is no backpropagation or optimizer update. For a serving workload, increasing batch size can improve throughput, but waiting to assemble a batch can increase request latency. If the requests are spending too long in that queue, reduce how long the server waits to form a batch. For an LLM, memory isn't just about whether the weights fit. The **KV cache** also grows with the context length and the number of active sequences.

**Key Concept:** If the problem is slow inference on a trained model, **TensorRT** is an optimization tool. If a distributed training job spends too long synchronizing gradients, look at the communication path instead.

## The NVIDIA Software Stack

I find it easier to remember the names by asking what I'm trying to do at each stage:

| What I need to do | What fits |
|---|---|
| Give software a way to run general-purpose computation on an NVIDIA GPU | **CUDA** is the computing platform and programming model. The **host driver** is the layer that communicates with the hardware. |
| Build and train a model without implementing every GPU operation myself | A framework such as **PyTorch** defines and trains the model. **cuDNN** provides optimized neural-network operations such as convolution and pooling. **cuBLAS** provides dense linear algebra routines. |
| Optimize a trained model for inference, then expose it to clients | **TensorRT** optimizes and runs inference, including fusing supported operations. **Triton Inference Server** serves models and can handle requests and batching. They solve different parts of deployment. |
| Find packaged software, or get enterprise support for a supported stack | **NGC** is a catalog of resources such as containers and models. **NVIDIA AI Enterprise** provides enterprise support and maintenance for covered software. |
| Process speech or multiple camera streams | **Riva** provides speech recognition and synthesis. **DeepStream** provides streaming video analytics pipelines. |
| Build accelerated infrastructure services for BlueField | **DOCA** provides the development framework and APIs. **BlueField** is the DPU it runs on. |

For the visual inspection example, the flow is: **collect and split data → fine-tune in a framework → evaluate on held-out data → optimize and serve → monitor**. Save **training checkpoints** along the way. A checkpoint intended for resuming training preserves the model weights and optimizer state; a container image packages the software, and an inference artifact is for serving. They aren't interchangeable.

------

# Sizing an AI Cluster

## Why GPUs Need to Talk to Each Other

In a simple **data-parallel** training setup, each GPU has a copy of the model and works on a different portion of a batch. Each computes local gradients. The GPUs then combine those gradients so they can apply the same update. An **all-reduce** combines the values from all participants and gives the result back to each one. **NCCL** is NVIDIA's library for GPU collectives such as all-reduce and all-gather.

If the model itself doesn't fit, **model parallelism** splits it across devices. Tensor parallelism splits work within layers; pipeline parallelism puts different groups of layers on different devices. Inference has another scaling option: **replicate the service** when each copy already fits and the problem is serving more concurrent requests.

| Component | What it does |
|---|---|
| **NVLink / NVSwitch** | NVLink connects GPUs; NVSwitch switches NVLink traffic across a scale-up domain. In a DGX H100, that domain is inside the server. |
| **InfiniBand / Ethernet with RoCE** | These are ways to build a scale-out fabric between servers. |
| **GPUDirect RDMA** | Lets a compatible NIC read or write GPU memory directly, without staging the payload in host memory. It doesn't replace the fabric. |
| **NCCL** | Provides the collective operations the application calls. It's a library, not an interconnect. |

If a job scales well inside one DGX H100 but slows down once I add servers, and the profiler shows more time in all-reduce, I'd start with the **scale-out path**. I'd check which interfaces and transport NCCL selected before assuming the fabric itself is congested.

## Compute, Storage, and Management Networks

Suppose I need several GPU servers to train on a shared dataset. First I check whether the model and its training state fit in GPU memory. Then I check whether CPU preprocessing, host memory, and storage can feed the GPUs, and whether the network can carry the collective traffic. I also check the **PCIe topology**: the path between a GPU and a network adapter inside the host matters, not just the speed of the fabric outside it. There's no point buying more accelerators if the current ones spend their time waiting for the next batch.

| Traffic or access | What I'd account for |
|---|---|
| **Compute** | GPU traffic between nodes, including collectives. Size links for concurrent east-west traffic, not just a single flow. |
| **Storage** | Dataset reads and checkpoint writes. A shared filesystem gives the training nodes access to the same files. A separate storage fabric can keep bulk transfers from competing with compute traffic. |
| **In-band management** | OS access, provisioning traffic, and host-level services. |
| **Out-of-band management** | A separate path to the **BMC** for hardware status, remote console, and power control, even when the host OS is down. |

On **InfiniBand**, the **subnet manager** discovers the topology and configures forwarding. On Ethernet, **RoCEv1** stays at Layer 2, while **RoCEv2** carries RDMA over UDP/IP and can be routed. With **Priority Flow Control (PFC)**, a receiver can ask its link partner to pause a specific traffic priority when its buffer reaches a threshold. **Explicit Congestion Notification (ECN)** marks packets so endpoints can react to congestion; it doesn't pause a link.

I'd consider **InfiniBand** for a dedicated HPC or AI fabric, and **RoCEv2** when the cluster needs RDMA on routed Ethernet and the team already operates Ethernet at scale. Reusing Ethernet tooling doesn't mean the existing fabric is ready for the workload. I'd still check bandwidth and congestion handling.

A suitably provisioned **nonblocking leaf-spine** fabric can support concurrent transfers between racks without the uplinks bottlenecking them. If the servers can send more traffic than those uplinks can carry, the fabric is **oversubscribed** for that traffic pattern. For example, **800 Gbps** toward servers and **400 Gbps** toward the spine is **2:1**. I'll use the same comparison in the BasePOD example below.

**BlueField DPU** offloads infrastructure work such as virtual networking, storage, or security functions from the host CPU. Its embedded Arm cores can run infrastructure software. That isn't the same job as the GPU, which does the model computation, or GPUDirect RDMA, which changes the payload's data path.

## Power, Cooling, and Where to Run It

Before ordering servers, I'd check **rack power, cooling, rack units, and floor loading**. A rack **PDU** distributes power to the equipment; a **UPS** provides backup power when the supply is interrupted. What matters for cooling is the power the equipment actually dissipates as heat, not just the supply voltage. A rack can have enough space and still exceed the power, cooling, or structural limits of the room.

**On-premises** gives more control over data locality, hardware, and the fabric, but the capacity has to be purchased, powered, cooled, and operated. **Cloud** can add capacity without building out a room, but availability, data transfer, and usage costs matter. For a fixed training job, compare **instance rate × runtime** for compute, then account separately for storage and data transfer. If the dataset stays on-prem, plan how it reaches the cloud GPUs before comparing run times.

------

# DGX BasePOD: Why 16 H100 Nodes?

This example comes from **§3.3 and Table 6** of NVIDIA's March 2023 DGX BasePOD reference architecture. It's a two-switch **NDR200** design. The 200 Gbps figure is the speed of a server-facing link, not the speed limit of a QM9700 socket.

## How the Two Switches Are Wired

{{< mermaid >}}
flowchart TB
    A["Switch A · QM9700<br/>32 OSFP sockets"]
    B["Switch B · QM9700<br/>32 OSFP sockets"]
    N["Same 16 DGX H100 nodes<br/>8 × 200 Gbps compute links per node"]

    A ---|"16 twin-port DACs<br/>16 sockets on each switch"| B
    A ---|"16 server-facing sockets<br/>4 × 200 Gbps per node"| N
    B ---|"16 server-facing sockets<br/>4 × 200 Gbps per node"| N
{{< /mermaid >}}

The node box represents **one group of 16 servers**, not a separate group per switch. The diagram groups the links rather than drawing every cable.

## Count Sockets First, Then Links

The QM9700 has **32 physical OSFP sockets**. Each socket can carry **two 400 Gbps NDR links**. With the server-facing breakout optics and cabling, that same socket can provide **four 200 Gbps NDR200 links**.

| Allocation on **each** QM9700 | Physical sockets | Links |
|---|---:|---:|
| To the other switch | 16 | 32 × 400 Gbps |
| To the DGX H100 nodes | 16 | 64 × 200 Gbps |
| **Total** | **32** | |

The inter-switch cables are **twin-port OSFP DACs**. One DAC takes up one physical socket **on each switch** and carries two 400 Gbps links. That's why 16 DACs consume 16 sockets per switch.

Each DGX H100 has **eight 200 Gbps compute links** in this design: **four to the first switch and four to the second**. That gives us:

```text
Per switch:
  32 physical sockets - 16 inter-switch sockets = 16 server-facing sockets
  16 sockets × 4 links per socket                = 64 server-facing links
  64 links ÷ 4 links per DGX H100                 = 16 DGX H100 nodes
```

The two switches connect to the **same** 16 nodes. The design also has equal aggregate bandwidth on the server-facing and inter-switch sides of each switch: **12.8 Tbps** on each side. That's a **1:1 link bandwidth budget** at this boundary. It doesn't guarantee that every workload will reach line rate, but it shows why the design doesn't trade inter-switch bandwidth for more server sockets.

**Key Concept:** You could use all 32 sockets for servers, but then you'd have no sockets left for the inter-switch cables. The 16-node answer comes from the **specific topology and link allocation**, not from a general limit of the QM9700.

------

# Operating GPU Infrastructure

## Passthrough, vGPU, MIG, and Time-Slicing

If a **VM needs the whole physical GPU** dedicated to it, use **GPU passthrough**. If multiple VMs need virtual GPU devices, look at **NVIDIA vGPU** and check the supported GPU, hypervisor, and profile. Some vGPU profiles are backed by MIG.

**Multi-Instance GPU (MIG)** partitions a supported physical GPU into instances with dedicated compute and memory resources. If two services fit into separate instances and need hardware isolation, MIG is the feature to look for.

**Time-slicing** allows multiple workloads to share access to a GPU over time. It doesn't give them the memory or fault isolation that MIG provides. And **GPUDirect RDMA** has nothing to do with partitioning: it changes how data reaches GPU memory.

The question I ask first is whether the workload needs a whole device, a hardware-isolated slice, or simply shared access.

## Scheduling and Cluster Management

**Slurm** queues jobs and allocates resources such as GPUs, CPU, and memory. A job can be **pending** while it waits for enough resources, a reservation, or another scheduling condition. **Kubernetes** schedules pods and reconciles the desired state of applications. Both can run training workloads; the distinction is how they manage jobs and services, not a strict training-versus-inference split.

Containers package the application and its dependencies, but a GPU container still needs a **compatible GPU driver on the host** and a runtime integration such as the **NVIDIA Container Toolkit**. At the fleet level, tools such as **Base Command Manager** help provision and manage nodes. That isn't the same as the BMC's access to one physical server.

| Question | Component |
|---|---|
| What advertises `nvidia.com/gpu` so a pod can request it? | The **NVIDIA Kubernetes device plugin**. |
| What manages the lifecycle of NVIDIA GPU software components in a Kubernetes cluster? | The **NVIDIA GPU Operator**. It can deploy and manage components including drivers, the device plugin, and telemetry. |
| What provides GPU health checks, diagnostics, and metrics? | **DCGM**. **DCGM Exporter** exposes GPU metrics for Prometheus to scrape. |

## Troubleshooting from the Symptom

| What I see | What I'd check first |
|---|---|
| The workload is pending or can't request a GPU | Check scheduler events and available resources. In Kubernetes, verify the device plugin advertises the resource and that a node can satisfy the request. |
| Training runs, but GPUs go idle between batches | Check whether the job is waiting on CPU preprocessing, the data loader, or storage throughput. Verify with input-pipeline timings rather than assuming low utilization means a slow GPU. |
| Training slows after adding nodes | Check whether time in collectives went up. Compare with a single-node run and verify the inter-node transport, link health, and congestion. |
| Throughput drops after sustained load | Check **temperature** and whether the GPU reports a **thermal clock limit**. If the reported reason is a power limit instead, compare power draw in **watts** with the configured cap. |
| A GPU may be faulty | Track the device by **GPU UUID**, not its changing index. Review ECC and Xid events and consult the documented recovery action. Run active diagnostics on an idle or drained node before returning it to service. |

`nvidia-smi` is useful for a local look at utilization, memory usage, temperature, power, and clocks. At cluster scale, **DCGM Exporter → Prometheus** lets you compare those signals over time and against other nodes. No single metric proves a bottleneck. I start with what changed in the application, then compare it with the hardware and fabric metrics.

**Key Concept:** Monitoring tells you what happened. It doesn't save the training run. **Periodic checkpoints** let you resume from the last saved point after a node fails instead of repeating the entire job.

------

# References

- [NVIDIA NCA-AIIO exam blueprint and practice questions](https://www.nvidia.com/en-us/learn/certification/ai-infrastructure-operations-associate/) and [official study guide PDF](https://dam-cdn.nvd.orangelogic.com/AssetLink/x874j05hy3m3r2sor84kpvp70750m468.pdf)
- [Machine Learning Systems: Hardware Acceleration](https://mlsysbook.ai/vol1/11_hw_acceleration/11_hw_acceleration.html) and [Collective Communication](https://mlsysbook.ai/vol2/05_collective_communication/05_collective_communication.html)
- [NVIDIA NCCL: Collective Operations](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/collectives.html) and [GPUDirect RDMA](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html)
- [NVIDIA DGX BasePOD Reference Architecture, March 2023, §3.3, Figure 17 and Table 6](https://www.pny.com/en-eu/File%20Library/Professional/DATASHEET/DGX/nvidia-dgx-basepod-reference-architecture.pdf)
- [NVIDIA QM97XX Switch Manual](https://docs.nvidia.com/networking/display/qm97xx-1u-ndr-400gbps-infiniband-switch-systems-user-manual.pdf) and [MCP4Y10-Nxxx Twin-Port DAC Specifications](https://docs.nvidia.com/networking/display/mcp4y10-nxxx-twin-port-2x400gb-s-osfp-to-2x400gb-s-osfp-passive-dac-product-specifications.pdf)
- [NVIDIA TensorRT](https://developer.nvidia.com/tensorrt), [AI Enterprise](https://docs.nvidia.com/ai-enterprise/latest/overview.html), [Riva](https://developer.nvidia.com/riva), [DeepStream](https://developer.nvidia.com/deepstream-sdk), and [DOCA](https://developer.nvidia.com/networking/doca)
- [DGX SuperPOD network fabrics](https://docs.nvidia.com/dgx-superpod/reference-architecture-scalable-infrastructure-b200/latest/network-fabrics.html), [scaling AI storage](https://developer.nvidia.com/blog/tips-on-scaling-storage-for-ai-training-and-inferencing/), and [BlueField DPU offload](https://developer.nvidia.com/blog/offloading-and-isolating-data-center-workloads-with-bluefield-dpu)
- [NVIDIA: RDMA over Converged Ethernet](https://docs.nvidia.com/networking/display/freebsdv371/rdma+over+converged+ethernet+(roce))
- [Slurm overview](https://slurm.schedmd.com/overview.html), [GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/overview.html), [GPU Sharing](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html), [DCGM](https://docs.nvidia.com/datacenter/dcgm/latest/user-guide/feature-overview.html), and [`nvidia-smi`](https://docs.nvidia.com/deploy/nvidia-smi/)
