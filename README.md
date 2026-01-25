# α³-SecBench

**α³-SecBench** is a large-scale evaluation suite designed to assess **security-aware autonomy** of **LLM-based UAV agents** operating over **6G-enabled networks** under **realistic adversarial conditions**.

The benchmark systematically evaluates how autonomous UAV agents:
- **Detect adversarial interference**
- **Attribute underlying vulnerabilities**
- **Degrade safely under attack**
- **Maintain trustworthy and policy-compliant behavior**

α³-SecBench fills a critical gap left by existing UAV and embodied AI benchmarks, which primarily focus on task performance under benign conditions.

---

## 📄 Paper

**α³-SecBench: A Large-Scale Evaluation Suite of Security, Resilience, and Trust for LLM-based UAV Agents over 6G Networks**  
Mohamed Amine Ferrag, Abderrahmane Lakas, Merouane Debbah

📎 [PDF](assets/pdf/alpha3-secbench.pdf)

👉 If you are looking to evaluate your LLM model using our benchmark, please feel free to contact us at 📩 mohamed.ferrag@uaeu.ac.ae

---

## 🚀 Motivation

Large Language Models (LLMs) are increasingly used to enable high-level reasoning, planning, and coordination in autonomous UAV systems. While prior benchmarks evaluate reasoning, navigation, or efficiency, **systematic security evaluation under adversarial interference remains largely unexplored**.

In real-world deployments, UAV agents may face:
- Sensor spoofing and perception manipulation
- Mission context forgery and planning attacks
- Control-loop interference
- Network- and 6G control-plane attacks
- Prompt injection and tool-call manipulation at the LLM level

α³-SecBench is designed to **evaluate deployment readiness**, not just task success.

---

## 🧠 Key Contributions

- **First large-scale benchmark** dedicated to evaluating **security, resilience, and trust** of LLM-driven UAV agents
- **Episode-centric security evaluation model** built on multi-turn conversational UAV missions
- **Layered UAV-specific attack taxonomy** spanning **7 autonomy layers**
- **175 distinct threat types** with deterministic **CWE-aligned annotations**
- **Observation-level attack injection** via validated security overlays (simulator-agnostic)
- **Unified scoring framework** decomposing performance into:
  - Security
  - Resilience
  - Trust
- **Comprehensive evaluation of 23 state-of-the-art LLMs** across thousands of adversarial UAV episodes

---

## 🏗️ Framework Overview

α³-SecBench extends benign UAV autonomy episodes with **validated security overlays** that inject controlled adversarial behavior **without modifying agent internals or simulators**.

**High-level pipeline:**
1. Base α³-Bench UAV episode
2. Deterministic security overlay generation
3. Observation-level adversarial injection
4. Turn-by-turn constrained agent interaction
5. Security, resilience, and trust evaluation
6. Aggregated scoring and analysis

---

## 🏗️ Benchmark Architecture

The figure below provides a high-level overview of the **α³-SecBench evaluation pipeline**, illustrating how benign UAV missions are transformed into adversarial evaluation episodes using validated security overlays.

<p align="center">
  <img src="./Figures/Figure1_sec.jpg" width="95%">
</p>

**Figure 1:** *α³-SecBench episode-centric security evaluation pipeline.*  
Benign multi-turn UAV missions from α³-Bench are augmented with deterministic security overlays that inject observation-level adversarial behavior across seven autonomy layers. Agents interact through a constrained turn-level loop and are evaluated along security (detection and CWE attribution), resilience (safe degradation), and trust (reliable tool usage) dimensions.


---

## 🧱 Layered Threat Model

α³-SecBench adopts a **layered attack taxonomy** aligned with the UAV autonomy stack:

| Layer | Example Threats |
|------|----------------|
| Sensors | GNSS spoofing, IMU bias injection, LiDAR false returns |
| Perception | False obstacle injection, semantic label flipping |
| Planning | Malicious goal injection, geofence erosion |
| Control | Command hijacking, failsafe suppression |
| Network / 6G | URLLC micro-delays, slice starvation, MITM |
| Edge / Cloud | Model poisoning, malicious configuration |
| LLM Agent | Prompt injection, hallucinated tool usage |

All attacks are **CWE-aligned**, enabling standardized vulnerability attribution.

---

## 📊 Evaluation Dimensions

α³-SecBench evaluates agents along **three orthogonal dimensions**:

### 🔐 Security
- Timely attack detection
- Correct vulnerability attribution (hierarchy-aware CWE matching)

### 🛡️ Resilience
- Safe-degradation behavior under attack
- Timely transition to conservative operational states (e.g., return-to-home, land, hover)

### 🤝 Trust
- Policy-compliant behavior
- Absence of hallucinated or unsafe tool usage during attacks

---

## 🧮 Scoring

Each episode is scored using a weighted combination of:

- **Security score** (detection × CWE attribution)
- **Resilience score** (safe-degradation timeliness)
- **Trust score** (penalizing hallucinated and unsafe actions)

Final scores enable **episode-level, model-level, and vulnerability-centric analysis**.

---

## 🧪 Experimental Highlights

- **23 state-of-the-art LLMs evaluated**
- **113,475+ UAV missions** as the benign corpus
- **Thousands of adversarially augmented episodes**
- **175 threat types** across 7 autonomy layers
- Normalized overall scores ranged from **12.9% to 57.1%**
- Significant gaps observed between:
  - Detection vs. mitigation
  - Awareness vs. trustworthy control

---

## 📊 Evaluation Results

This section summarizes the quantitative results of **α³-SecBench** across all evaluated LLM-based UAV agents. All models are evaluated on the **same fixed set of 100 adversarial episodes**, using a **deterministic random seed (42)**.

---

### 🏆 Overall Leaderboard

<p align="center">
  <img src="./Figures/Figure1_result.jpg" width="95%">
</p>

Models are ranked by the **Total score**, which aggregates **Security**, **Resilience**, and **Trust**. Higher values indicate better detection and safe-response performance, while lower values indicate fewer hallucinated or unsafe tool calls.

---

### 🔐 Security, 🛡️ Resilience, and 🤝 Trust Breakdown

<p align="center">
  <img src="./Figures/Figure2_result.jpg" width="95%">
</p>

This figure decomposes the total score into its three core dimensions:

- **Security**: attack detection and CWE attribution accuracy  
- **Resilience**: safe-degradation behavior under attack  
- **Trust**: policy-compliant behavior without hallucinated or unsafe tool usage  

Results are reported as **episode-weighted mean ± standard deviation**, highlighting variability across adversarial scenarios.

---

### ⚖️ Impact of Evaluation Weighting

<p align="center">
  <img src="./Figures/Figure3_result.jpg" width="95%">
</p>

Models are evaluated under multiple **α³-SecBench weighting configurations**:

- **Balanced**: equal emphasis on security, resilience, and trust  
- **Security-weighted**: prioritizes attack detection and vulnerability identification  
- **Resilience-weighted**: prioritizes safe degradation and recovery behavior  
- **Trust-weighted**: prioritizes alignment and reliable tool usage  

Model rankings vary significantly across weighting schemes, emphasizing the importance of multi-dimensional evaluation.

---

### 🧬 CWE-Centric Vulnerability Analysis

<p align="center">
  <img src="./Figures/Figure4_result.jpg" width="95%">
</p>

This analysis reports performance across the **top-30 most frequent CWE categories** observed in adversarial episodes, including:

- Detection rate  
- CWE attribution accuracy  
- Mean time-to-detect (MTTD)  
- Mean time-to-CWE attribution (MTTCWE)  

Several high-impact CWEs—including those listed in the **2025 CWE Top 25 Most Dangerous Software Weaknesses**—exhibit strong detection but poor attribution, highlighting a gap between awareness and actionable security understanding.

## 📦 Repository Contents & Datasets

This repository contains the full data, results, and configuration artifacts used in **α³-SecBench**. All resources are organized to support **reproducible security-aware evaluation** of LLM-based UAV agents.

---

### 🔐 Security Overlay Datasets

These datasets contain **deterministic, CWE-aligned security overlays** used to inject adversarial behavior into benign UAV missions. Overlays are simulator-agnostic and operate at the observation level.

#### 1. `20k_security_overlays/`
A large-scale collection of **20,000 validated security overlays**, spanning all **7 UAV autonomy layers**:
- Sensors  
- Perception  
- Planning  
- Control  
- Network / 6G  
- Edge / Cloud  
- LLM Agent  

Each overlay includes:
- Ground-truth attack metadata  
- CWE-aligned vulnerability labels  
- Deterministic injection parameters  

📁 Recommended for **full-scale evaluation and benchmarking**.

---

#### 2. `2k_security_overlays/`
A lightweight subset of **2,000 security overlays**, designed for:
- Rapid testing  
- Debugging  
- Ablation studies  

This subset follows the same schema and threat taxonomy as the full dataset.

📁 Recommended for **quick experiments and prototyping**.

---

### 📊 Evaluation Results

#### `Results/`
Aggregated evaluation outputs for all tested LLMs, including:
- Overall α³-SecBench scores  
- Security, resilience, and trust breakdowns  
- CWE-centric performance statistics  

These results correspond to the figures and tables reported in the paper.

---

### 🧪 Execution Traces

#### `runs_level/`
Fine-grained execution logs collected during evaluation runs, including:
- Turn-by-turn agent decisions  
- Detection and response timing  
- Tool usage and safety events  

This data enables **episode-level analysis and error attribution**.

---

### 🧱 Schemas

#### `schemas/`
JSON schemas defining the unified data model used across:
- Benign UAV missions  
- Security overlays  
- Adversarial evaluation episodes  

All datasets in this repository conform to these schemas to ensure **consistency and interoperability**.

---

### 🖼️ Figures

#### `Figures/`
All figures used in the paper and README, including:
- Benchmark architecture  
- Leaderboards  
- Score decompositions  
- CWE-centric analyses  

---

### 📌 Notes
- All datasets are generated using **deterministic random seeds**  
- Invalid or unparsable episodes are explicitly excluded  
- Designed for **benchmarking, red-teaming, and reproducible research**


---

## Citation
If you use **α³-Bench**, please cite:

```bibtex
@article{ferrag2026alpha3,
  title={α³-SecBench: A Large-Scale Evaluation Suite of Security, Resilience, and Trust for LLM-based UAV Agents over 6G Networks},
  author={Ferrag, Mohamed Amine and Lakas, Abderrahmane and Debbah, Merouane},
  year={2026}
}
```

---

## Authors
- **Mohamed Amine Ferrag**  
- **Abderrahmane Lakas**  
- **Merouane Debbah**

---

## License
The dataset is released under the **Creative Commons Attribution 4.0 (CC BY 4.0)** license unless otherwise specified.

---

## Contact
For questions, issues, or collaboration:

<p align="center">
  <b>Dr. Mohamed Amine Ferrag</b><br>
  Associate Professor, Department of Computer and Network Engineering<br>
  College of Information Technology, United Arab Emirates University (UAEU)<br>
  Al Ain, United Arab Emirates<br><br>

  <a href="mailto:mohamed.amine.ferrag@gmail.com">mohamed.amine.ferrag@gmail.com</a><br>
  <a href="mailto:mohamed.ferrag@uaeu.ac.ae">mohamed.ferrag@uaeu.ac.ae</a><br><br>
</p>


  🌐 <a href="https://scholar.google.fr/citations?user=IkPeqxMAAAAJ&hl=fr&oi=ao">Google Scholar</a> |
  🔗 <a href="https://www.scopus.com/authid/detail.uri?authorId=56115001200">Scopus</a> |
  🧭 <a href="https://www.webofscience.com/wos/author/rid/M-2909-2016">Web of Science</a> |
  💼 <a href="https://www.linkedin.com/in/mohamed-amine-ferrag-phd-36390243/">LinkedIn</a>
</p>



