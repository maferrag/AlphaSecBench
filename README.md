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

## 📁 Repository Structure

