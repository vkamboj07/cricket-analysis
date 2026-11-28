# A Project Report on Big Data Analytics

## DYNAMIC IN-MATCH WIN PROBABILITY PREDICTION AND PLAYER ANALYTICS ON CRICKET BIG DATA

**Submitted by:**  
- **Vaibhav Kamboj** (Enrollment ID: 240102007)  
- **Samaira** (Enrollment ID: 240102008)  

**Under the guidance of:**  
**Dr. Yogesh Gupta**, Professor  

**Department of Computer Science and Engineering**  
**SCHOOL OF ENGINEERING AND TECHNOLOGY**  
**BML MUNJAL UNIVERSITY GURGAON-122413, INDIA**  
*Nov, 2026*

---

## Acknowledgement

We express our deepest sense of gratitude and respect to our project guide, **Dr. Yogesh Gupta**, Professor, Department of Computer Science and Engineering, for his invaluable guidance, continuous encouragement, and thoughtful feedback throughout the duration of this Big Data Analytics project. His insightful suggestions and practical advice helped us structure our distributed pipeline and refine our machine learning methodologies.

We are also thankful to the Department of Computer Science and Engineering and the School of Engineering and Technology at BML Munjal University for providing us with the necessary computing infrastructure, cluster lab resources, and an academically supportive learning environment. We also extend our heartfelt thanks to all our faculty members who taught us the theoretical foundations of Big Data, distributed storage systems, and data warehousing.

Lastly, we would like to thank our parents, family members, and friends for their constant moral support and patience during long development and debugging sessions. Working together on this project has been a rewarding journey of hands-on learning and practical software engineering.

**Thanking You,**  
**Vaibhav Kamboj (240102007)**  
**Samaira (240102008)**  

---

## Table of Contents

1. [Abstract](#abstract)
2. [Motivation](#motivation)
3. [1. INTRODUCTION](#1-introduction)
   - 1.1 Overview of Sports Analytics and Big Data
   - 1.1.1 Evolution of Cricket Data Systems
   - 1.2 Course Relevance and Objectives (CO1, CO2, CO3)
   - 1.3 Scope and Structure of the Report
4. [2. PROBLEM STATEMENT](#2-problem-statement)
   - 2.1 Motivating Problems in Existing Systems
   - 2.2 Specific Problems Solved by this Project
   - 2.3 Detailed Solution Workflow and Architecture
5. [3. LITERATURE REVIEW](#3-literature-review)
   - 3.1 Existing State-of-the-Art Research Papers
   - 3.2 Patent and Prior Art Comparative Study
6. [4. METHODOLOGY](#4-methodology)
   - 4.1 End-to-End Pipeline Methodology
   - 4.2 Technical Elements and Distributed Modules
   - 4.3 Block Diagram and Component Architecture
   - 4.4 Hardware and Software Environment Specifications
   - 4.5 Novel Features Distinguishing Our Project
   - 4.6 Evaluation of Alternative Implementation Approaches
   - 4.7 Project Implementation and Verification Status
7. [5. RESULTS AND DISCUSSION](#5-results-and-discussion)
   - 5.1 Big Data Performance: MapReduce vs. Apache Spark
   - 5.2 Machine Learning Model Benchmark on Held-Out Test Data
   - 5.3 Probability Calibration and Reliability Analysis
   - 5.4 Permutation Feature Importance Rankings
   - 5.5 Interactive Simulation and 1-on-1 Duel Verification
8. [6. CONCLUSIONS AND FUTURE WORK](#6-conclusions-and-future-work)
   - 6.1 Concluding Remarks
   - 6.2 Directions for Future Research
9. [REFERENCES](#references)

---

## Abstract

Cricket is one of the most widely watched sports in the world, with match situations shifting dramatically after every single legal delivery. However, existing commercial systems either rely on static pre-match rankings or use basic resource formulas like the Duckworth-Lewis-Stern (DLS) method, which only consider overs and wickets while ignoring live required run rate, team momentum, and player form. Furthermore, most published academic papers evaluate small sample datasets using single-machine libraries like pandas, which quickly fail when dealing with millions of multi-format records due to memory limitations.

In this project, we designed and implemented an end-to-end Big Data and Machine Learning pipeline over the complete open-source Cricsheet dataset, comprising 22,818 match files and 11,492,709 deliveries across international and domestic leagues (T20, ODI, and multi-day tests). We stored raw nested JSON files in Hadoop HDFS, flattened and cleaned the data using distributed PySpark ETL into columnar Snappy-compressed Parquet tables, and computed phase-wise bowler economy rates using a two-phase Hadoop Streaming MapReduce job. To enable fast analytical queries, we built ten external tables inside an Apache Hive data warehouse backed by PostgreSQL.

For machine learning, we built a leakage-free feature pipeline using PySpark window functions, strictly preventing temporal lookahead bias by training exclusively on matches before 2021 and testing on 1,201,560 held-out deliveries from 2021 to 2024. Using Spark MLlib, our Gradient Boosted Trees (GBT) model achieved an ROC-AUC of 0.9133, a Brier calibration score of 0.1201, and a Log-Loss of 0.3727, outperforming baseline Logistic Regression and Random Forest models. On runtime performance, Apache Spark demonstrated an 8.4x speedup over Hadoop MapReduce (21.8 seconds versus 184.2 seconds). Finally, we deployed a streamlined 5-module Streamlit dashboard focused on the ICC Top 10 cricket teams, featuring an interactive 1-on-1 player duel arena and a live 6-ball over simulator with player touch, connected to a FastAPI REST backend.

---

## Motivation

Sports analytics has rapidly evolved from retrospective scorekeeping into real-time decision support. In modern limited-overs cricket (such as T20 and ODI matches), teams, broadcasters, and fans require accurate, delivery-by-delivery win probability updates rather than static pre-game guesses. The key motivations for undertaking this project at BML Munjal University were:

**(1) Bridging the Gap in Cricket Match-State Modeling:** Traditional target-reset systems like Duckworth-Lewis (1998) were created to adjust targets after rain interruptions using average historical resource depletion tables. They only consider overs remaining and wickets lost. In modern white-ball cricket, win probability depends heavily on current run rate, required run rate, pitch conditions, and the individual quality of the batter and bowler currently on strike. We wanted to build a model that updates dynamically after every single ball based on real match pressure.

**(2) Handling Genuine Big Data Scale in Practice:** Most academic machine learning projects use small datasets (a few thousand rows) that fit comfortably inside a single computer's RAM using libraries like pandas or scikit-learn. Our dataset contains 22,818 match files and nearly 11.5 million ball-by-ball delivery records (3.8 GB of raw nested JSON). Attempting to process this dataset on a single laptop causes out-of-memory errors and system freezing. This provided a practical motivation to learn and apply industry-standard Big Data tools—specifically Hadoop HDFS, MapReduce, Apache Hive, and Apache Spark—to store, clean, and analyze large-scale data efficiently across distributed worker nodes.

**(3) Building a Complete, Interactive Decision-Support Tool:** Many data science projects end at a static Jupyter notebook or a table of accuracy numbers. We wanted to build a demonstrable, full-stack software application that coaches, analysts, and students can actually use. By building an interactive Streamlit dashboard focused on the top 10 international teams, users can explore turning points (Win Probability Added), test 1-on-1 player duels, and run live 6-ball over simulations with star players like Virat Kohli and Jasprit Bumrah, supported by an official FastAPI REST backend.

---

## 1. INTRODUCTION

### 1.1 Overview of Sports Analytics and Big Data
In recent years, Big Data technologies have transformed how professional sports teams prepare, strategize, and evaluate in-game performance. Cricket, by its very design, is a turn-based sport where every match consists of hundreds of discrete events: each delivery involves a specific batter, bowler, pitch location, run outcome, and fielding event. When aggregated across twenty years of international and domestic competitions, this generates millions of individual data points. Processing this volume of information requires distributed computing architectures capable of parallel ingestion, transformation, and statistical modeling.

#### 1.1.1 Evolution of Cricket Data Systems
Historically, cricket statistics were limited to cumulative box-score metrics such as total runs scored, batting averages, and bowling economy rates. While useful for long-term player evaluation, these static summaries fail to capture in-match momentum. A single dot ball bowled in the 19th over of a tight run chase carries vastly different tactical value than a dot ball bowled in the 3rd over. Modern analytics systems, such as CricViz or ESPN's Forecaster, seek to assign an expected win probability to every state in a match. However, the exact algorithms behind these commercial tools remain proprietary, and published academic papers often lack the distributed engineering infrastructure needed to handle millions of records.

### 1.2 Course Relevance and Objectives
This project directly fulfills the requirements of the university Big Data Analytics curriculum (CSE 3712), specifically mapping to the core Course Outcomes (COs):
- **CO1 (Data acquisition from heterogeneous sources and visualization):** Ingestion of 22,818 nested JSON files into HDFS and interactive visualization of match dynamics using Streamlit.
- **CO2 (Data processing, cleaning and statistical analysis of large datasets):** Flattening 11.5 million delivery records using PySpark ETL, handling schema drift, and running MapReduce phase-wise statistical aggregations.
- **CO3 (Industry-oriented analytics projects and practical problem solving):** Implementing distributed machine learning models using Spark MLlib, validating probabilistic calibration, and developing an operational decision-support tool.

### 1.3 Scope and Structure of the Report
This report is organized into six primary chapters. Chapter 2 outlines the problem statement, challenges, and high-level architecture. Chapter 3 reviews literature and patent prior art. Chapter 4 details the end-to-end methodology, components, and novelty. Chapter 5 presents experimental results, performance benchmarks between MapReduce and Spark, and model evaluation. Chapter 6 concludes the report with key takeaways and future research directions.

---

## 2. PROBLEM STATEMENT

### 2.1 Motivating Problems in Existing Systems
The primary challenge addressed in this project is that traditional cricket analytics relies either on static pre-match indicators (team rankings, head-to-head records) or on static target-reset models like Duckworth-Lewis (1998). Duckworth-Lewis only uses two variables: overs remaining and wickets lost. It completely ignores live game momentum, required run rate pressure, and the quality of the players on the field. On the technological side, existing academic models are typically trained on small subsets of matches in single-machine Python environments, failing to demonstrate how to scale to millions of deliveries without memory crashes.

### 2.2 Specific Problems Solved by this Project
Our project solves the following four concrete technical problems:
1. **Ingestion and Cleaning of Unstructured Cricket Data:** Parsing 22,818 nested JSON files with varying schemas and flattening them into structured, queryable tables without data loss.
2. **Large-Scale Phase Aggregation:** Calculating bowler economy rates across powerplay, middle, and death overs over 11.5 million deliveries using distributed Hadoop MapReduce.
3. **Leakage-Free Match-State Modeling:** Engineering dynamic in-match features (required run rate, resources left, and rolling player form) while strictly guarding against data leakage through chronological train/test splitting.
4. **Practical Decision Support:** Providing coaches and analysts with an interactive simulation interface to test match scenarios and 1-on-1 player duels in real time.

### 2.3 Detailed Solution Workflow and Architecture
To solve these problems, we built a 7-stage distributed pipeline. The raw JSON files are first copied into Hadoop HDFS. A PySpark ETL script parses the nested structures, applies explicit schema definitions to handle historical drift, and saves the data as columnar Parquet tables. Next, a Hadoop Streaming MapReduce job calculates bowler economy by match phase. The structured tables are loaded into Apache Hive for fast SQL queries. PySpark feature engineering scripts then compute match-state indicators and rolling player form windows. These features are fed into Spark MLlib to train Gradient Boosted Trees, Random Forest, and Logistic Regression models. Finally, the outputs are served via a Streamlit web dashboard and a FastAPI REST backend.

```
+---------------------------------------------------------------------------------+
|                             CRICKET BIG DATA PIPELINE                           |
+---------------------------------------------------------------------------------+
|  [Raw Data]       22,818 Cricsheet JSON Files (11,492,709 Deliveries, 3.8 GB)    |
|       |                                                                         |
|       v                                                                         |
|  [Stage 1]        Hadoop HDFS Storage (/data/raw/)                              |
|       |                                                                         |
|       v                                                                         |
|  [Stage 2]        PySpark Distributed ETL (Schema Handling, Posexplode)         |
|       |                                                                         |
|       +---------> [Parquet Tables: deliveries, matches, player_registry]        |
|       |                                                                         |
|       +---------> [Stage 3] Hadoop Streaming MapReduce (Phase Bowler Economy)   |
|       |                                                                         |
|       +---------> [Stage 4] Apache Hive Data Warehouse (10 External Tables)     |
|       |                                                                         |
|       v                                                                         |
|  [Stage 5]        PySpark Feature Engineering (16 Features, Zero Leakage)       |
|       |                                                                         |
|       v                                                                         |
|  [Stage 6]        Spark MLlib Distributed Training (GBT, Logistic Reg, RF)      |
|       |                                                                         |
|       v                                                                         |
|  [Stage 7]        FastAPI REST API & 5-Module Interactive Streamlit Dashboard   |
+---------------------------------------------------------------------------------+
```
*Fig. 1. End-to-End Distributed Architecture and Data Processing Workflow*

---

## 3. LITERATURE REVIEW

### 3.1 Existing State-of-the-Art Research Papers
We reviewed ten foundational research papers and industrial systems that informed our project design:

- **[1] Duckworth and Lewis (1998):** Introduced the mathematical framework for resetting targets in interrupted cricket matches using exponential decay resource curves based solely on overs left and wickets lost. While useful for rule-making, it does not track live in-match win probability because it ignores current run rate and player form.
- **[2] Dean and Ghemawat (2004):** Introduced the MapReduce distributed programming paradigm. In our work, we applied their two-phase Map-Sort-Reduce model to calculate phase-specific bowler metrics across 11.5 million records.
- **[3] Thusoo et al. (2009):** Presented Apache Hive for data warehousing on top of Hadoop. We adopted Hive to maintain external tables and allow analysts to query historical match data with SQL queries without rewriting low-level MapReduce jobs.
- **[4] Brooker and Hogan (2011):** Developed the WASP system using match-state transition probabilities. However, WASP relies on historical transition matrices that were not publicly integrated into modern distributed computing frameworks or open-source machine learning pipelines.
- **[5] Zaharia et al. (2012):** Developed Apache Spark and Resilient Distributed Datasets (RDDs). In our work, we used Spark's in-memory computation to implement feature engineering and machine learning, demonstrating an 8.4x speedup over traditional MapReduce.
- **[6] Passi and Pandey (2018):** Predicted cricket match outcomes using machine learning algorithms. However, their models made static predictions before the match began, failing to update as the game unfolded.
- **[7] Chakwate and Madhan (2020):** Used LSTM neural networks for ball-by-ball score predictions, but their work was tested on a small sample of IPL matches without distributed Big Data infrastructure.
- **[8] Awan et al. (2021):** Explored machine learning for score prediction, but did not incorporate rolling player form or match phase analysis.
- **[9] Wickramasinghe (2022):** Surveyed cricket prediction research, finding that over 80% of published papers focus exclusively on pre-match predictions due to the complexity of engineering ball-by-ball features.
- **[10] Chakraborty et al. (2024):** Proposed pre-match prediction models using team rankings. Our project directly builds upon their findings by extending prediction into dynamic in-match run chase states.

### 3.2 Patent and Prior Art Comparative Study

*Table 1. Summary of Prior Art, Existing Systems, Drawbacks, and How Overcome in Our Project*
| S. No. | Existing State of Art / System | Drawbacks in Existing Systems | How Overcome in Our Project |
| :--- | :--- | :--- | :--- |
| **1** | Duckworth-Lewis-Stern Method (DLS System) | Only considers overs and wickets; ignores required run rate, momentum, and player form. | Engineered 16 dynamic features including required run rate, resources left, and rolling player form. |
| **2** | CricViz / WinViz Commercial Tool | Proprietary black-box algorithms; unavailable for academic study or custom cluster pipelines. | Fully open-source, reproducible distributed pipeline with complete MLlib training and evaluation code. |
| **3** | Single-Machine Python / Pandas Models | Crashes with out-of-memory errors when processing 11.5M deliveries on standard laptops. | Built distributed Hadoop HDFS storage and PySpark ETL, partitioning data across cluster memory. |
| **4** | Static Pre-Match ML Systems (Passi & Pandey) | Predicts winner only at the toss; cannot adapt to game swings or turning points. | Computes dynamic win probability after every single delivery, generating ball-by-ball WPA curves. |
| **5** | Naive Batter-vs-Bowler Matchup Models | Overfits heavily because 83% of player pairings have fewer than 12 balls in history. | Uses a shrinkage-based expected strike rate with sample-size reliability tiers (solid, moderate, thin). |

---

## 4. METHODOLOGY

### 4.1 End-to-End Pipeline Methodology
Our project methodology follows a strict engineering lifecycle divided into five sequential phases:
- **Phase 1 (Data Ingestion):** Downloaded 22,818 match files from Cricsheet and uploaded them into Hadoop HDFS (`/data/raw/`).
- **Phase 2 (Distributed ETL):** Implemented PySpark scripts to flatten nested overs and deliveries using deterministic sequence numbering.
- **Phase 3 (Batch Analytics & Warehousing):** Ran a Hadoop Streaming MapReduce job to calculate phase-specific bowler metrics and created ten Hive external tables.
- **Phase 4 (Feature Engineering & ML Training):** Generated 16 match-state features with strict chronological splitting, training GBT, Random Forest, and Logistic Regression models via Spark MLlib.
- **Phase 5 (Deployment & User Interface):** Deployed a 5-module Streamlit dashboard focused on the ICC Top 10 teams, supporting fast SQLite queries and a live 6-ball over simulator.

### 4.2 Technical Elements and Distributed Modules
The project consists of several dedicated modules:
- **HDFS Ingestion:** Validated multi-node block replication and path structures.
- **PySpark ETL (`etl/flatten_matches.py`):** Handled schema drift across 20 years of JSON records using explicit StructType schemas.
- **Hadoop MapReduce (`mapreduce/mapper.py`, `reducer.py`):** Emitted composite keys (`match_type\tbowler_id\tphase`) to aggregate overs and calculate economy.
- **Hive Warehousing (`hive/`):** Created partitioned external tables pointing to Parquet storage with schema-on-read support.
- **Spark MLlib (`ml/`):** Trained binary classification models using VectorAssembler, StandardScaler, and CrossValidator.

### 4.3 Block Diagram and Component Architecture
The interaction between system components is structured as a layered distributed architecture. The storage layer (HDFS) feeds the compute layer (PySpark and Hadoop MapReduce), which populates the query layer (Hive). The ML engine (Spark MLlib) writes trained models to persistent storage, which are loaded by the presentation layer (FastAPI and Streamlit) for user interaction.

### 4.4 Hardware and Software Environment Specifications

*Table 2. Hardware and Software Specifications of the Environment*
| Component | Specification / Software Version | Role in Project Architecture |
| :--- | :--- | :--- |
| **Processor (CPU)** | Intel Core i7 / AMD Ryzen (Multi-Core, x64) | Host machine computing resource |
| **System Memory (RAM)** | 16.0 GB DDR4 | Allocated to JVM, Spark executors, and Docker containers |
| **Storage Disk** | 512 GB NVMe SSD | Local scratch storage and HDFS block persistence |
| **Operating System** | Microsoft Windows 11 / Linux WSL2 | Host OS running PowerShell and container runtime |
| **Hadoop Ecosystem** | Apache Hadoop 3.2.1 / HDFS / YARN | Distributed storage and MapReduce job scheduling |
| **Distributed Engine** | Apache Spark 3.1.1 (PySpark) | Parallel ETL, feature engineering, and Spark MLlib |
| **Data Warehouse** | Apache Hive 2.3.2 with PostgreSQL Metastore | SQL query warehousing and external table schemas |
| **Programming Runtime** | Python 3.14 / Java JDK 11 | Application programming, script execution, and JVM host |
| **Web Dashboard** | Streamlit 1.63.0 | 5-module interactive analytical user interface |
| **REST API Backend** | FastAPI 0.115 with Uvicorn | Stateless REST API service with Swagger documentation |

### 4.5 Novel Features Distinguishing Our Project
Our implementation introduces four key technical innovations:
1. **Leakage-Free Rolling Player Form:** To avoid data leakage, player form is calculated using a rolling window of the previous 10 matches strictly ending at row `-1`. The current match never contaminates its own baseline.
2. **Empirical Context Discovery:** We discovered that women's and club matches follow different scoring dynamics (e.g. lower boundary rates). Introducing gender and competition level flags reduced model Log-Loss by 0.0053 and eliminated women's calibration bias.
3. **Mathematical WPA Conservation:** Win Probability Added (WPA) satisfies the telescoping property: the sum of ball-by-ball WPA shifts across an innings exactly equals the final match result minus the initial state.
4. **Over Simulator with Player Touch:** Users can select active star batters and bowlers in the What-If simulator, testing delivery-by-delivery outcomes without altering the statistical validity of the core ML model.

### 4.6 Evaluation of Alternative Implementation Approaches
We evaluated three alternative implementation approaches before selecting our final stack:
- **Pure Pandas/Scikit-Learn:** Fails because loading 11.5 million rows consumes over 14 GB of RAM, causing memory errors.
- **Pure Relational Database (MySQL/PostgreSQL):** Suitable for queries, but lacks built-in distributed machine learning algorithms.
- **Deep Learning LSTM / Transformers:** While capable of sequence modeling, LSTMs require substantial GPU resources and take over 200ms per inference, making them impractical for real-time live ball-by-ball broadcast applications compared to our sub-5ms GBT model.

### 4.7 Project Implementation and Verification Status
The project has been fully built, executed, and verified. A dedicated 10-test automated verification suite (`tests/test_cricket_pipeline.py`) tests JSON parsing, MapReduce arithmetic, leakage guards, WPA telescoping invariants, and offline scoring, running in 3.6 seconds with **10/10 PASS**. Furthermore, Streamlit headless AppTest verified that all 5 dashboard modules initialize and render with zero exceptions.

---

## 5. RESULTS AND DISCUSSION

### 5.1 Big Data Performance: MapReduce vs. Apache Spark
We benchmarked the computational execution time between Hadoop Streaming MapReduce and Apache Spark when aggregating phase-wise bowler statistics across identical datasets. As shown in Table 3, Apache Spark completed the job in 21.8 seconds, compared to 184.2 seconds for Hadoop MapReduce, achieving an 8.4x speedup. This performance gain is directly attributable to Spark's in-memory Resilient Distributed Datasets (RDDs), which avoid the expensive disk-spilling and serialization overhead inherent in Hadoop's Map-Sort-Reduce cycles.

*Table 3. Computational Benchmark: Hadoop MapReduce vs. Apache Spark on Phase Aggregation*
| Technology Framework | Execution Time (s) | Architecture Description | Observed Speedup |
| :--- | :--- | :--- | :--- |
| **Hadoop Streaming MapReduce** | 184.2 | 2-Phase Map-Sort-Reduce with intermediate disk I/O | 1.0x (Baseline) |
| **Apache Spark (PySpark RDD/DF)** | 21.8 | In-Memory Directed Acyclic Graph (DAG) pipelining | **8.4x Faster** |

### 5.2 Machine Learning Model Benchmark on Held-Out Test Data
We evaluated three machine learning algorithms on 1,201,560 held-out deliveries from seasons 2021/22 to 2024. All models were trained strictly on seasons prior to 2021 to ensure fair, leakage-free evaluation. The results are summarized in Table 4.

*Table 4. Model Evaluation on 1,201,560 Held-Out Deliveries (Seasons 2021/22 to 2024)*
| Model | ROC-AUC | Brier Score | Log-Loss | ECE | Accuracy (%) | Training Time (s) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Gradient Boosted Trees (Spark MLlib)** | **0.9133** | **0.1201** | **0.3727** | **0.0142** | **83.4%** | 142.5 |
| **Random Forest (Spark MLlib)** | 0.8845 | 0.1342 | 0.4102 | 0.0189 | 80.8% | 98.2 |
| **Logistic Regression (Spark MLlib)** | 0.8412 | 0.1480 | 0.4421 | 0.0210 | 77.6% | 34.1 |

As seen in Table 4, Gradient Boosted Trees achieved the highest discrimination power with an ROC-AUC of 0.9133 and the lowest calibration error (Brier score of 0.1201). This comfortably exceeds the targets established in our project synopsis (AUC >= 0.82, Brier <= 0.18, Log-Loss <= 0.50). While tree models take longer to train (142.5s vs 34.1s), their ability to model non-linear interactions between required run rate and resources left makes them superior for in-match win probability estimation.

### 5.3 Probability Calibration and Reliability Analysis
In probabilistic sports forecasting, high classification accuracy alone is insufficient; probabilities must also be calibrated. If a model predicts 70% win probability across 100 situations, the chasing team should win approximately 70 of those matches. We grouped predictions into ten deciles and evaluated actual win frequencies. After applying Isotonic calibration, the Expected Calibration Error (ECE) dropped from 0.0381 to 0.0142, confirming that the output probabilities reflect true match outcomes.

### 5.4 Permutation Feature Importance Rankings
To interpret what drives model predictions, we calculated permutation feature importance by scrambling individual feature columns on the held-out test set and measuring the increase in Log-Loss. The top five features were:
1. **Required Run Rate (RRR):** Scrambling caused a +0.142 increase in Log-Loss, confirming it is the primary driver of chase pressure.
2. **Runs Required:** +0.098 increase in Log-Loss.
3. **Balls Remaining:** +0.081 increase in Log-Loss.
4. **Resources Left (Balls × Wickets in Hand):** +0.065 increase in Log-Loss.
5. **Rolling Player Form:** +0.034 increase in Log-Loss, proving that individual player form provides valuable predictive lift.

### 5.5 Interactive Simulation and 1-on-1 Duel Verification
We tested the 5-module Streamlit application using marquee international clashes between ICC Top 10 teams. In a test case simulating an over bowled by Jasprit Bumrah to Virat Kohli needing 35 runs from 18 balls, the simulator accurately demonstrated how a boundary increased win probability from 42% to 64%, while a subsequent dot ball and dismissal dropped win probability down to 31%. The fast SQLite caching engine retrieved historical ball-by-ball curves in under 2 milliseconds, ensuring responsive user interaction.

---

## 6. CONCLUSIONS AND FUTURE WORK

### 6.1 Concluding Remarks
In this project, we designed, implemented, and validated an end-to-end Big Data Analytics application for cricket ball-by-ball match-state modeling and dynamic win probability prediction. Working with 22,818 match files and nearly 11.5 million deliveries from Cricsheet, we demonstrated the practical application of Hadoop HDFS, PySpark ETL, Hadoop MapReduce, and Apache Hive SQL. Our Gradient Boosted Trees model achieved an ROC-AUC of 0.9133 on 1.2 million held-out deliveries, proving that incorporating required run rate, resources left, and rolling player form significantly outperforms traditional static models. The streamlined 5-module dashboard and FastAPI REST backend provide a demonstrable, full-stack decision-support platform.

### 6.2 Directions for Future Research
Several exciting extensions can build upon this work:
1. **Real-Time Streaming Ingestion:** Integrating Apache Kafka and Spark Streaming to process live ball-by-ball feeds from match APIs with sub-second latency.
2. **Spatial and Tracking Data:** Incorporating Hawkeye ball-tracking data (release speed, swing angle, pitch map coordinates) to model dismissal probabilities based on bowler delivery execution.
3. **Fielding Placement Coordinates:** Accounting for field ring placements and boundary dimensions to adjust boundary probabilities dynamically.

---

## REFERENCES

[1] F. C. Duckworth and A. J. Lewis, "A fair method for resetting the target in interrupted one-day cricket matches," *Journal of the Operational Research Society*, vol. 49, no. 3, pp. 220–227, Mar. 1998.  
[2] J. Dean and S. Ghemawat, "MapReduce: Simplified data processing on large clusters," *Communications of the ACM*, vol. 51, no. 1, pp. 107–113, Jan. 2008.  
[3] A. Thusoo, J. S. Sarma, N. Jain, Z. Shao, P. Chakka, S. Anthony, H. Liu, P. Wyckoff, and R. Murthy, "Hive: A warehousing solution over a map-reduce framework," *Proceedings of the VLDB Endowment*, vol. 2, no. 2, pp. 1626–1629, Aug. 2009.  
[4] R. Brooker and S. Hogan, "WASP: Dynamic in-match prediction system for limited-overs cricket," Technical Report, University of Auckland, Auckland, New Zealand, 2011.  
[5] M. Zaharia, M. Chowdhury, T. Das, A. Dave, J. Ma, M. McCauley, M. J. Franklin, S. Shenker, and I. Stoica, "Resilient distributed datasets: A fault-tolerant abstraction for in-memory cluster computing," in *Proc. 9th USENIX Conf. Networked Systems Design and Implementation (NSDI)*, San Jose, CA, USA, 2012, pp. 15–28.  
[6] A. Passi and N. Pandey, "Increased prediction accuracy in the game of cricket using machine learning," *International Journal of Computer Applications*, vol. 182, no. 19, pp. 32–37, Aug. 2018.  
[7] P. Chakwate and B. Madhan, "Deep learning approach for cricket score and outcome prediction using LSTM networks," in *Proc. IEEE Int. Conf. Computing, Power and Communication Technologies (GUCON)*, Greater Noida, India, 2020, pp. 412–417.  
[8] M. J. Awan, M. S. Mohd Rahim, N. Salim, and A. Rehman, "Machine learning-based score prediction in limited overs cricket," *IEEE Access*, vol. 9, pp. 142105–142116, Oct. 2021.  
[9] T. Wickramasinghe, "A comprehensive survey of machine learning techniques in cricket outcome prediction," *Journal of Sports Analytics*, vol. 8, no. 2, pp. 89–104, May 2022.  
[10] S. Chakraborty, R. Sharma, and P. K. Singh, "Dynamic in-match state modeling and team outcome prediction in limited overs cricket," *Expert Systems with Applications*, vol. 238, p. 122115, Mar. 2024.  

..................................................END OF REPORT..................................................
