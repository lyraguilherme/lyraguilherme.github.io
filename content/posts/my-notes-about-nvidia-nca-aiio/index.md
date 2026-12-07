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

A manufacturer can use sensor readings for **predictive maintenance** and camera feeds for **visual inspection**. A retailer can use purchase history for **recommendations**, and a contact center can use **speech recognition** to turn calls into text.

More data and faster accelerators helped make larger models practical. Reusable frameworks and pre-trained models lowered the barrier for smaller teams. Instead of training a vision model from scratch, a team can reuse what it has already learned and **fine-tune** it on images of its own products. That's an example of **transfer learning**.

## CPU versus GPU

A **CPU** is good at general-purpose work, control flow, and tasks that don't have much parallelism. In a training server it can coordinate the workload and prepare the next **batch**, the group of examples processed together. A **GPU** is designed for high-throughput parallel work, such as the matrix operations used in neural networks. The two complement each other. Adding GPUs doesn't help if the CPU or the storage path can't feed them.

**Key Concept:** GPU memory **capacity** determines how much working data fits. Memory **bandwidth** determines how quickly that data can be read or written. On a discrete GPU, the weights in use normally reside in device memory, not on the disk where the model artifact is stored.

## Weights, Tensors, and Gradients

**Weights** are numbers the model learns during training and uses to make predictions. A **tensor** is an array of numbers organized in a specific shape. A **matrix** is a two-dimensional tensor: it arranges those numbers in rows and columns. Not all tensors contain weights; they can also contain inputs or gradients.

For a **linear layer with three inputs and two outputs**, the weight matrix has one column per input and one row per output. To calculate an output, the layer uses the weights in that output's row. The shape keeps each weight matched to both the input it applies to and the output it helps calculate.

![A weight matrix with one column per input and one row per output. The highlighted cell is the weight for Input 2 when calculating Output 1.](weight-tensor-shapes.svg)

The **loss** is the score training tries to minimize. A **gradient** measures how sensitive the loss is to small changes in the weights. There is one gradient value for each trainable weight, so the gradient tensor has the same shape as the corresponding weight tensor. **Backpropagation** computes those gradient values. It does not update the weights.

The **optimizer** uses the gradients to update the numbers in the weight tensors. The model's code, architecture, and tensor shapes stay the same in a standard training step. The predictions can change because the weights have changed.

## Training versus Inference

**Training** runs the model to make predictions, then computes gradients and updates the weights. Training also keeps intermediate layer results, called **activations**, for backpropagation. Activations, gradients, and the values the optimizer keeps between updates (**optimizer state**) can all take up GPU memory in addition to the weights.

During **inference**, the model uses its existing weights to produce a result. There is no backpropagation or optimizer update. Processing more requests together can improve throughput, but waiting to form a batch adds latency.

**Key Concept:** If requests wait for a **batch to form**, shorten the batch formation delay. If requests wait because **all model instances are busy**, add serving capacity. When the model fits on one GPU, additional GPUs can run separate copies of the service, each handling its own requests.

When a **large language model (LLM)** generates text, it processes small pieces of text called **tokens**. The **KV cache** stores intermediate results for earlier tokens, called keys and values, so the model can reuse them when generating the next token. The cache uses more memory as sequences get longer or more requests run at once.

**Key Concept:** If the problem is slow inference on a trained model, **TensorRT** is an optimization tool. If a distributed training job spends too long synchronizing gradients, look at the communication path instead.

## The NVIDIA Software Stack

| Component | What it does |
|---|---|
| **NVIDIA host driver** | Communicates with the GPU hardware. |
| **CUDA** | Provides the platform and programming model for general-purpose computing on NVIDIA GPUs. |
| **cuDNN** | Provides GPU-optimized neural-network operations such as convolution and pooling. |
| **cuBLAS** | Provides GPU-optimized dense linear algebra routines. |
| **PyTorch** | Provides a framework for defining and training models. |
| **TensorRT** | Optimizes and runs inference, including fusing supported operations. |
| **Triton Inference Server** | Serves models to clients and handles inference requests and batching. |
| **NGC** | Provides a catalog of resources such as containers and models. |
| **NVIDIA AI Enterprise** | Provides enterprise support and maintenance for covered software. |
| **Riva** | Provides speech recognition and synthesis. |
| **DeepStream** | Provides streaming video analytics pipelines. |
| **DOCA** | Provides the framework and APIs for developing accelerated infrastructure services on BlueField DPUs. |

For the visual inspection example, the flow is: **collect and split data → fine-tune in a framework → evaluate on held-out data → optimize and serve → monitor**.

**Key Concept:** A **training checkpoint** saves model weights and optimizer state so training can resume after an interruption. A **container image** packages the application and its dependencies. An **inference artifact** is the model in a form the serving runtime can load. They aren't interchangeable.

------

# Sizing an AI Cluster

## Why GPUs Need to Talk to Each Other

In **data-parallel training**, GPUs exchange gradients to keep their copies of the model in sync. Each GPU processes a different slice of the same batch, so it computes gradients from different examples. If the GPUs updated their weights using only those local gradients, their model copies could diverge.

**All-reduce** combines the local gradients from all GPUs and returns the full combined result to every GPU, so each copy can apply the same update.

| Collective | What each GPU gets |
|---|---|
| **All-reduce** | Every GPU gets the full reduced result. For gradient synchronization, the reduction is typically a sum, with averaging handled by the training framework. |
| **Reduce, then broadcast** | Reduce sends the combined result to one GPU. Broadcast sends that result to the others. The end result matches all-reduce, but the communication pattern is different. |
| **Reduce-scatter** | Each GPU receives only its assigned slice of the reduced result. In sharded training, each GPU can use its gradient slice to update the weights it is responsible for. |
| **All-gather** | Every GPU receives the pieces held by all the GPUs, without adding them together. A sharded model can use it to assemble the weights needed for a computation. |

**NCCL** is NVIDIA's library for GPU collectives. It moves and combines tensors; it doesn't compute gradients or update weights.

**Key Concept:** All-reduce describes the result, not how the data travels. **Ring** and **tree** are ways to implement it. A **reduce-scatter followed by an all-gather** can also produce an all-reduce result: the first operation reduces the data into slices, and the second distributes those reduced slices to everyone.

If the model is too large for one GPU, **model parallelism** splits the model instead of the batch. **Tensor parallelism** divides the work within a layer across GPUs. **Pipeline parallelism** puts different groups of layers on different GPUs. In both cases, GPUs communicate because part of the model needs results computed on another GPU.

## Scale-Up and Scale-Out Fabrics

In a DGX H100 cluster, **scale-up** connects GPUs within a server, while **scale-out** connects servers. **Remote Direct Memory Access (RDMA)** lets network adapters transfer data directly between systems' memory without either CPU copying the payload.

| Component | What it does |
|---|---|
| **NVLink / NVSwitch** | NVLink connects GPUs; NVSwitch switches NVLink traffic across a scale-up domain. In a DGX H100, that domain is inside the server. |
| **InfiniBand** | Carries RDMA natively between nodes on a dedicated fabric. The **Subnet Manager (SM)** discovers devices, calculates paths, and configures the switches' forwarding tables. |
| **Ethernet with RoCE** | **RDMA over Converged Ethernet (RoCE)** carries RDMA over Ethernet. **RoCEv1** stays at Layer 2, while **RoCEv2** carries RDMA over UDP/IP and can cross routed networks. |
| **Explicit Congestion Notification (ECN)** | Marks packets so endpoints can react to congestion without waiting for packet loss. |
| **Priority Flow Control (PFC)** | When a receive buffer reaches its configured threshold, the receiver asks its directly connected sender to temporarily pause traffic for that priority, not the whole link. |
| **GPUDirect RDMA** | Lets a compatible NIC read or write GPU memory directly, without staging the payload in host memory. It doesn't replace the fabric. |

An existing Ethernet fabric still needs enough bandwidth and appropriate congestion controls for RoCE traffic.

If a job scales well inside one DGX H100 but spends more time in all-reduce after adding servers, start with the **scale-out path**. Check which interfaces and transport NCCL selected before assuming the fabric is congested.

## Compute, Storage, and Management Networks

When several GPU servers train on a shared dataset, the model and its training state have to fit in the GPU memory available under the chosen training strategy. During training, storage supplies the data, CPUs preprocess it, and host memory buffers batches before they reach the GPUs. The servers also exchange data through collective operations. That traffic travels over PCIe between each GPU and its network adapter, so the path inside the server can limit throughput even when the network between servers has bandwidth to spare. If the GPUs spend much of their time waiting for batches or for other GPUs to finish exchanging data, adding more accelerators won’t necessarily make training faster.

| Component | What it carries |
|---|---|
| **Compute fabric** | GPU traffic between nodes, including collectives. Size links for concurrent east-west traffic, not just a single flow. |
| **Storage network** | Dataset reads and checkpoint writes. A shared filesystem gives the training nodes access to the same files. A separate storage fabric can keep bulk transfers from competing with compute traffic. |
| **In-band management network** | OS access, provisioning traffic, and host-level services. |
| **Out-of-band management network** | A separate path to the **BMC** for hardware status, remote console, and power control, even when the host OS is down. |

A **nonblocking leaf-spine** design has enough aggregate uplink capacity for concurrent transfers between racks. An individual link can still get congested if traffic is unevenly distributed. If the servers can send more traffic than the uplinks can carry in aggregate, the uplinks are **oversubscribed**. For example, **800 Gbps** of server-facing bandwidth and **400 Gbps** of uplink bandwidth gives a **2:1** ratio.

## BlueField DPU

The **BlueField DPU** offloads infrastructure work such as virtual networking, storage, or security functions from the host CPU. Its **embedded Arm cores** run infrastructure control software on the DPU. **DOCA** provides the APIs and libraries used to build those services; it isn't the hardware that runs them.

The GPU performs the model computation. **GPUDirect RDMA** changes how data reaches GPU memory. Neither serves the same role as the DPU.

## Power, Cooling, and Where to Run It

Before ordering servers, check **rack power, cooling, rack space in rack units (U), and floor loading**. A **power distribution unit (PDU)** distributes power to the equipment; an **uninterruptible power supply (UPS)** provides backup power when the supply is interrupted. Size cooling for the power the equipment draws: nearly all of it becomes heat. A rack can have enough space and still exceed the room's power, cooling, or structural limits.

**On-premises** gives more control over data locality, hardware, and the fabric, but the capacity has to be purchased, powered, cooled, and operated. **Cloud** can add capacity without building out a room, but availability, data transfer, and usage costs matter. For a fixed training job, compare **instance rate × runtime** for compute, then account separately for storage and data transfer. If the dataset stays on-prem, plan how it reaches the cloud GPUs before comparing run times.

------

# DGX BasePOD: Why 16 H100 Nodes?

This example comes from **§3.3 and Table 6** of NVIDIA's March 2023 DGX BasePOD reference architecture. It's a two-switch **NDR200** design. The 200 Gbps figure is the speed of a server-facing link, not the speed limit of a QM9700 socket.

## How the Two Switches Are Wired

![Two QM9700 switches connect to each other with 16 twin-port DACs and to the same 16 DGX H100 nodes with four 200 Gbps links per node from each switch.](basepod-topology.svg)

The node box represents **one group of 16 servers**, not a separate group per switch. The diagram groups the links rather than drawing every cable.

## Count Sockets First, Then Links

The QM9700 is a **64-port NDR switch** with **32 physical OSFP sockets**. Those are different counts: each socket takes one module or cable plug and carries **two 400 Gbps NDR ports**. On the server-facing side, breakout optics and cabling split those two ports into **four 200 Gbps NDR200 links** per socket.

| Component connected to **each** QM9700 | Physical sockets | Links |
|---|---:|---:|
| **Other QM9700 switch** | 16 | 32 × 400 Gbps |
| **DGX H100 nodes** | 16 | 64 × 200 Gbps |
| **Total** | **32** | |

The inter-switch cables are **twin-port OSFP direct-attach copper cables (DACs)**. One DAC takes up one physical socket **on each switch** and carries two 400 Gbps links. That's why 16 DACs consume 16 sockets per switch.

Each DGX H100 has **eight 200 Gbps compute links** in this design: **four to the first switch and four to the second**. The socket budget works out as follows:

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

Choose based on what the workload needs: a whole device, a hardware-isolated slice, or shared access.

## Scheduling and Cluster Management

Slurm and Kubernetes can both run GPU training workloads. They schedule different units and neither requires the other.

| Component | What it schedules | What it does |
|---|---|---|
| **Slurm** | Jobs | Queues jobs, allocates requested resources such as GPUs, CPU cores, and memory, and launches the jobs on the assigned nodes. |
| **Kubernetes** | Pods | Places pods on nodes that can meet their resource requests. A Kubernetes Job creates the pods that run a task to completion. |

**Key Concept:** A Slurm job is **`PENDING`** when it has been submitted but hasn't started, for example because the requested GPUs aren't available. It is **`RUNNING`** once resources are allocated and the job is executing. The GPU count tells Slurm how many GPUs to allocate, not how the training framework should split the work. See [Slurm job state codes](https://slurm.schedmd.com/job_state_codes.html) for other states.

Containers package the application and its dependencies, but a GPU container still needs a **compatible GPU driver on the host** and a runtime integration such as the **NVIDIA Container Toolkit**. At the fleet level, tools such as **Base Command Manager** help provision and manage nodes. That isn't the same as the BMC's access to one physical server.

| Component | What it does |
|---|---|
| **NVIDIA Kubernetes device plugin** | Advertises `nvidia.com/gpu` so pods can request GPUs. |
| **NVIDIA GPU Operator** | Deploys and manages GPU software components in Kubernetes, including drivers, the device plugin, and telemetry. |

## GPU Monitoring and Diagnostics

Use monitoring to see what a GPU reports over time. Use active diagnostics to test whether the GPU functions before returning it to service.

| Component | What it does |
|---|---|
| **`nvidia-smi`** | Shows GPU utilization, memory use, temperature, power, and clocks on a host. |
| **NVIDIA Data Center GPU Manager (DCGM)** | Provides GPU health checks, metrics, and active diagnostics. |
| **DCGM Exporter** | Exposes GPU metrics for Prometheus to scrape. |
| **Prometheus** | Collects metrics over time so they can be compared across GPUs and nodes. |

Record the **GPU UUID** with metrics and errors. It identifies the same GPU across records even if its device index changes. Check for **ECC memory errors** and **Xid events** reported by the NVIDIA driver, and consult the documented recovery action.

**Key Concept:** If a node is idle or drained and needs to be validated before returning to service, run **active diagnostics** that exercise GPU compute and device memory. Monitoring counters alone don't test those paths.

## Troubleshooting from the Symptom

| Component | Symptom | First checks |
|---|---|---|
| **Scheduler and device plugin** | The workload is pending or can't request a GPU. | Check scheduler events and available resources. In Kubernetes, verify the device plugin advertises the resource and that a node can satisfy the request. |
| **Input pipeline** | GPUs go idle between batches. | Check CPU preprocessing, data loader timings, and storage throughput before assuming the GPU is slow. |
| **Compute fabric** | Training slows after adding nodes. | Check whether time in collectives went up. Compare with a single-node run and verify the inter-node transport, link health, and congestion. |
| **GPU cooling and power** | Throughput drops after sustained load. | Check **temperature** and whether the GPU reports a **thermal clock limit**. If the reported reason is a power limit instead, compare power draw in **watts** with the configured cap. |
| **GPU hardware** | A GPU may be faulty. | Correlate errors by GPU UUID and validate the affected GPU with active diagnostics before returning it to service. |

Match the time of the application slowdown with changes in GPU and fabric metrics before deciding which resource is holding up the job.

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
