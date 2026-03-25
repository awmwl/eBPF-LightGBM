# Real-Time Intrusion Detection and Defense Framework Based on eBPF + LightGBM

This project focuses on a **real-time intrusion detection and defense framework based on eBPF + LightGBM**, aiming to achieve a balance between **detection performance** and **resource overhead**, while enabling **online deployment on resource-constrained edge devices**.

The overall framework consists of three tightly connected modules:

- **Traffic Processing Module**: uses eBPF/XDP in kernel space for network traffic collection and flow-level feature extraction
- **Anomaly Detection Module**: performs real-time binary classification in user space using LightGBM
- **Blacklist Defense Module**: blocks malicious traffic sources based on detection results

In addition to the framework itself, this repository also includes experiments on concurrent flows, model inference latency, CPU overhead, as well as dataset preprocessing and model comparison, which together support the design and evaluation of the proposed system.

---

## Background

In online intrusion detection scenarios on edge devices, traditional solutions often face several challenges:

- Full traffic analysis usually introduces high overhead and struggles to meet real-time requirements
- Complex models may achieve strong detection performance, but their inference cost is often too high for resource-constrained environments
- Detection and defense are often designed separately, lacking an integrated closed-loop protection mechanism

To address these issues, this project proposes a real-time intrusion detection and defense framework that combines **eBPF-based traffic feature extraction** with **LightGBM-based user-space inference**. By leveraging the low-overhead packet processing capability of eBPF/XDP and the lightweight inference characteristics of LightGBM, the framework seeks to preserve detection effectiveness while maintaining low runtime cost. In addition, it integrates an XDP-based blacklist mechanism to form a closed-loop workflow of **detection → update → blocking**.

---

## Framework Design

### 1. Real-Time Traffic Processing Based on eBPF

To enable low-overhead traffic collection and feature extraction, the traffic processing module introduces **eBPF** in kernel space for maintaining flow-level states and computing features.

Its main characteristics are as follows:

- The eBPF program is attached to the network interface at the **XDP** layer
- Flow-level states are maintained using the four-tuple: **source IP, destination IP, source port, and destination port**
- Since XDP only processes packets in the receive direction (RX), the feature design focuses on information that can be extracted **online from RX traffic**
- Final input features are selected through candidate feature screening and feature importance analysis, considering both **discriminative power** and **computational cost**

Considering that mainstream intrusion detection datasets often rely on complete flow-level statistical features, while per-packet detection introduces excessive computation overhead, this project adopts a **flow-completion-based detection strategy**:

- The end of a flow is determined by checking **FIN** and **RST** flags in the TCP header
- Once a flow is completed, its corresponding features are calculated and written into an eBPF Map
- The user-space program then reads these flow-level features for subsequent inference

For communication between kernel space and user space, the project uses a **Ring Buffer eBPF Map**. Compared with approaches such as polling hash maps, the Ring Buffer is more suitable for one-way high-frequency event delivery, offering lower latency and lower implementation complexity.

---

### 2. Anomaly Detection Mechanism Based on LightGBM

The anomaly detection module runs in user space and adopts **LightGBM (Light Gradient Boosting Machine)** as the core detection model to meet the requirements of **lightweight deployment** and **real-time inference** on edge devices.

Its main properties include:

- The input consists of **flow-level features** read from the Ring Buffer
- The output is a **binary classification result**: normal traffic or anomalous traffic
- A **binary classification** strategy is used instead of multi-class classification

The reason for using binary classification is that, in real-time edge-side defense scenarios, the most critical task is to quickly determine whether the current traffic is anomalous. Compared with multi-class classification, binary classification usually:

- has a simpler structure
- introduces lower inference overhead
- is more robust under class imbalance
- is easier to directly connect with downstream defense actions

During the offline stage, the dataset is used to train a LightGBM model, and the trained model is exported in a lightweight format such as `.pkl`. During online detection, the user-space program directly loads the trained model and performs real-time inference on the flow features delivered from kernel space.

---

### 3. XDP-Based Blacklist Defense

To rapidly handle malicious traffic once it is identified, this project further designs an **XDP-based blacklist blocking mechanism**.

The workflow is as follows:

1. The anomaly detection module in user space identifies malicious traffic
2. The malicious source address is written into a kernel-space blacklist eBPF Map
3. The XDP program performs a fast blacklist lookup at the front of the network stack
4. If the source address hits the blacklist, the packet is dropped immediately
5. Otherwise, the packet continues to the traffic processing module for feature extraction and detection

The blacklist is implemented using **`BPF_MAP_TYPE_LPM_TRIE`**, which supports **Longest Prefix Match (LPM)**. This design supports:

- precise blocking of a single IP address (e.g., `/32` for IPv4 or `/128` for IPv6)
- aggregated blocking of an IP prefix for more efficient rule expression

Through this mechanism, the system forms an integrated online defense loop of **detection → update → blocking**.

---

## Repository Structure

```text
.
├── flow/
├── flowinfer/
├── CPUOverhead.ipynb
├── rx_lightGBM.ipynb
└── README.md
