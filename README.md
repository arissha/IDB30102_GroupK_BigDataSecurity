# IDB30102_GroupK_BigDataSecurity

## Research Title
**A Hybrid Layered Security Framework for Privacy-Preserving and Scalable Big Data Storage and Processing** *(Working Title – to be finalized by the group)*

## Group Information
- **Course:** IDB30102 – Research Methodology (October 2026)
- **Institution:** Universiti Kuala Lumpur Malaysian Institute of Information Technology (UniKL MIIT)
- **Programme:** Bachelor of Cybersecurity Technology (BCSS)
- **Lecturer:** Dr. Delina Beh Mei Yin
- **Group:** K
- **Research Area:** Big Data Security (Secure storage & processing, privacy, distributed systems)
- **Group Members:**
  1. **Member 1 (Leader):** Tengku Nor Arissha Binti Tengku Nashruddin (52215125159)
  2. **Member 2:** Muhammad Farhan Bin Ismail (52215225203)
  3. **Member 3:** Aliya Natasha (52215125049)
  4. **Member 4:** Muhammad Syafiq Bin Ridzuan (52215125897)

## What We Are Solving (Research Problem)
1. **Heavy overhead vs. weak defaults:** Distributed platforms like HDFS often leave encryption, TLS, and strong access controls turned off by default. On the other hand, adding standard or layered encryption tends to slow things down, spike CPU usage, or rely on outdated methods like DES for key protection.
2. **Privacy vs. accuracy and small-scale testing:** Many privacy-preserving and decentralized approaches (differential privacy, federated learning, k-anonymity, blockchain/IPFS) reduce analytical accuracy, lack proper attribute revocation, or are only tested on small, simulated setups instead of realistic big data scales.

## Research Aim
To propose a scalable, privacy-preserving Big Data Security framework that keeps distributed storage and processing safe without adding too much overhead or hurting data usefulness.

## Research Objectives
- **RO1:** Review and compare existing Big Data Security techniques, privacy-preserving methods, and their gaps across distributed environments (2022–2026).
- **RO2:** Design a layered Big Data Security architecture that combines lightweight/hybrid encryption, fine-grained access control, and privacy-preserving controls with early technical components.
- **RO3:** Build a clear evaluation plan using suitable datasets, baselines, and measurable security/performance metrics.

## Proposed Solution
We plan to use a layered security approach for distributed platforms (such as Hadoop/HDFS and Apache Spark) that brings together:
- Lightweight/hybrid encryption for data at rest and secure transfers
- Fine-grained Attribute-Based Access Control (ABAC) for data with different sensitivity levels
- Privacy-preserving analytics and integrity checks to reduce data leakage and tampering

*(Our system architecture diagram and flowchart will be placed in `03_Architecture_and_Flowchart/`.)*

## Methodology & Development Model
- **Research Methodology:** Design Science Research (DSR) / Experimental *(to be confirmed by Member 3)*
- **Development Model:** Iterative and Incremental *(or "Not applicable" if no prototype is built)*

## Proposed Evaluation Plan
- **Baseline:** Standard/default distributed setup (e.g., default HDFS or baseline encryption).
- **Dataset / Testbed:** Publicly available or synthetic datasets (such as Synthea/SynSocial or sample log streams) on a local/virtualized test environment. *(No restricted or confidential data will be uploaded here.)*
- **Metrics:** Encryption/decryption time, throughput, write/query latency, CPU usage, and privacy–utility accuracy trade-offs.

## Repository Structure
- `README.md` – Project overview, objectives, and team guide
- `01_Research_Papers/` – Paper metadata, DOIs, and official links (no copyrighted PDFs)
- `02_Literature_Review/` – Literature comparison tables, summaries, and gap analysis
- `03_Architecture_and_Flowchart/` – System architecture diagram and process flowchart
- `04_Source_Code/` – Preliminary scripts, configs, and proof-of-concept files
- `05_Data_or_Sample_Input/` – Non-restricted sample data and official dataset URLs
- `06_Results_or_Expected_Output/` – Expected outputs, benchmark tables, and metrics
- `07_References/` – Complete APA 7th references and external resource links

## Objective-to-Repository Mapping
| Objective | Supporting Component | Folder |
| :--- | :--- | :--- |
| **RO1** | Existing techniques, comparisons, and gap review | `01_Research_Papers/`, `02_Literature_Review/` |
| **RO2** | Architecture, flowchart, and early technical components | `03_Architecture_and_Flowchart/`, `04_Source_Code/` |
| **RO3** | Sample inputs, evaluation plan, and expected outputs | `05_Data_or_Sample_Input/`, `06_Results_or_Expected_Output/` |

## Tools & How to Run
- **Expected Tools:** Python, Java, Hadoop/HDFS, Apache Spark, Apache Ranger/Atlas, Docker/VirtualBox *(update to match final uploads in `04_Source_Code/`)*.
- **Execution Steps:** *(To be updated once preliminary code is pushed to `04_Source_Code/`.)*
