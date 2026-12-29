# IDB30102_GroupK_BigDataSecurity

## Research Title
**A Hybrid Layered Security Framework for Privacy-Preserving and Scalable Big Data Storage and Processing** *(Working Title – finalize with team)*

## Group Information
- **Course:** IDB30102 – Research Methodology (October 2026)
- **Institution:** Universiti Kuala Lumpur Malaysian Institute of Information Technology (UniKL MIIT)
- **Programme:** Bachelor of Cybersecurity Technology (BCSS)
- **Lecturer:** Dr. Delina Beh Mei Yin
- **Group:** K
- **Assigned Research Area:** Big Data Security (Secure storage and processing; privacy; distributed systems)
- **Group Members:**
  1. **Member 1 (Leader):** Tengku Nor Arissha Binti Tengku Nashruddin (52215125159)
  2. **Member 2:** Muhammad Farhan Bin Ismail (52215225203)
  3. **Member 3:** Aliya Natasha (52215125049)
  4. **Member 4:** Muhammad Syafiq Bin Ridzuan (52215125897)

## Research Problem
1. **Security vs. Performance Overhead in Distributed Storage:** Distributed big data platforms such as Hadoop Distributed File System (HDFS) often lack strong default protections (e.g., encryption and TLS disabled by default), while applying conventional or poorly optimized encryption schemes introduces significant latency, CPU overhead, and key-management weaknesses on large-scale datasets.
2. **Privacy–Utility Trade-offs and Limited Large-Scale Validation:** Existing privacy-preserving and decentralized mechanisms (such as differential privacy, federated learning, k-anonymity, and blockchain/IPFS) frequently trade off analytical accuracy for privacy, lack fine-grained attribute revocation, or are evaluated only on small, simulated datasets without attack-scenario testing.

## Research Aim
To propose and outline a scalable, privacy-preserving Big Data Security framework that protects distributed data at rest, in transit, and during processing while maintaining acceptable performance overhead and analytical utility.

## Research Objectives
- **RO1:** To investigate and compare existing Big Data Security mechanisms, privacy-preserving techniques, and their limitations across distributed storage and processing environments (2022–2026).
- **RO2:** To design a layered Big Data Security architecture incorporating lightweight encryption, fine-grained access control, and privacy-preserving mechanisms supported by preliminary technical components.
- **RO3:** To formulate and evaluate a structured testing plan using representative datasets, baselines, and performance/security metrics.

## Proposed Solution & Architecture
The proposed solution adopts a layered defense approach for distributed big data environments (e.g., Hadoop/HDFS and Apache Spark). It combines:
- Lightweight/hybrid encryption for data at rest and secure transmission channels;
- Fine-grained Attribute-Based Access Control (ABAC) for multi-sensitivity datasets;
- Privacy-preserving analytics and integrity verification to minimize leakage and tampering risks.

*(Detailed architecture diagram and process flowchart will be uploaded to `03_Architecture_and_Flowchart/` by Member 3.)*

## Research Methodology & Development Model
- **Research Methodology:** Design Science Research (DSR) / Experimental *(Confirm final choice with Member 3)*
- **Development Model:** Iterative and Incremental *(Write "Not applicable" if no prototype/system is built)*

## Proposed Evaluation Plan
- **Baseline:** Unencrypted or standard baseline distributed storage/processing setup (e.g., default HDFS/encryption baseline).
- **Dataset / Test Environment:** Publicly available or synthetic big data benchmark datasets (e.g., Synthea/SynSocial or log stream samples) on a virtualized/distributed testbed *(No confidential/restricted data uploaded)*.
- **Metrics:** Encryption/decryption time, throughput, write/query latency, CPU/memory usage, and privacy–utility / accuracy trade-offs.

## Repository Structure
- `README.md` – Project overview, objectives, and repository guide
- `01_Research_Papers/` – Paper metadata, DOIs, and official links (no copyrighted PDFs)
- `02_Literature_Review/` – Literature review analysis tables, comparisons, and gap analysis
- `03_Architecture_and_Flowchart/` – System architecture diagram and process flowchart
- `04_Source_Code/` – Preliminary scripts, configs, and proof-of-concept components
- `05_Data_or_Sample_Input/` – Non-restricted sample data, descriptions, and official dataset URLs
- `06_Results_or_Expected_Output/` – Expected outputs, benchmark tables, and evaluation metrics
- `07_References/` – Full APA 7th references and external resource acknowledgements

## Objective-to-Repository Mapping
| Objective | Supporting Component | GitHub Location |
| :--- | :--- | :--- |
| **RO1** | Study existing methods, comparisons, and research gaps | `01_Research_Papers/`, `02_Literature_Review/` |
| **RO2** | Architecture, flowchart, and preliminary technical components | `03_Architecture_and_Flowchart/`, `04_Source_Code/` |
| **RO3** | Sample inputs, dataset links, evaluation plan, and expected outputs | `05_Data_or_Sample_Input/`, `06_Results_or_Expected_Output/` |

## Expected Tools & Execution Instructions
- **Expected Languages & Tools:** Python, Java, Hadoop/HDFS, Apache Spark, Apache Ranger/Atlas, Docker/VirtualBox *(update to match final `04_Source_Code/`)*.
- **Execution Instructions:** *(To be updated once preliminary scripts are added to `04_Source_Code/`.)*
