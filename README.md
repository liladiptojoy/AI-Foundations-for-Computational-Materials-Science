<h1 align="center">
AI Foundations for Computational Materials Science
</h1>

<h3 align="center">
Mathematical Foundations, Algorithmic Implementation, and Scientific Machine Learning
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/XGBoost-006600?style=flat-square" />
  <img src="https://img.shields.io/badge/LightGBM-228B22?style=flat-square" />
  <img src="https://img.shields.io/badge/SHAP-8247E5?style=flat-square" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch_Geometric-3C2179?style=flat-square" />
  <img src="https://img.shields.io/badge/DGL-00599C?style=flat-square" />
</p>

<p align="center">
  Statistical Learning · Differentiable Programming · Model Interpretability · Graph Representation Learning
</p>

---

## Overview

This repository documents an independent, project-based study of general-purpose machine learning frameworks undertaken as preparation for research in computational materials science.

My academic background in Materials Science and Engineering at the University of Rajshahi, together with two years of experimental research in materials synthesis and characterization, motivates my transition toward data-driven computational methods for understanding materials behavior and structure–property relationships.

Building upon prior experience in scientific computing, materials data processing, and fundamental machine learning concepts, I am pursuing an integrated study of seven computational frameworks through a common, programmatically generated dataset.

The central objective is to develop a rigorous understanding of mathematical formulations, algorithmic mechanisms, numerical behavior, and computational implementation before progressing toward specialized materials informatics software.

This approach is intended to develop the ability not only to apply established computational methods, but also to critically evaluate their assumptions, adapt their implementations, and investigate their suitability for scientific problems.

---

## Computational Notebooks

| Notebook | Computational Focus | Google Colab |
|:---|:---|:---:|
| Part I | Mathematical foundations and core implementations | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/liladiptojoy/AI-Foundations-for-Computational-Materials-Science/blob/main/AI_Learning_01.ipynb) |

The notebooks follow a sequential computational workflow, with successive implementations building upon shared datasets, mathematical foundations, experimental configurations, and computational artifacts.

Notebooks are published progressively as the study develops.

### Execution Instructions

1. Open the notebook using the **Open in Colab** button.
2. Navigate to **Runtime → Change runtime type**.
3. Select **T4 GPU** under Hardware accelerator, if available, for GPU-dependent experiments.
4. Execute the environment configuration and dependency installation cells.
5. Mount Google Drive as instructed within the notebook to preserve datasets and computational artifacts.
6. Execute the notebook sequentially to maintain computational consistency and experimental continuity.

### Computational Environment

The implementations are designed for Google Colab using Python and the scientific computing ecosystem. GPU resources are recommended for deep learning and graph-based computational experiments, while CPU execution is sufficient for many statistical learning and numerical computing tasks.

Software compatibility, dependency requirements, and runtime configurations are documented within the notebooks.

## Computational Frameworks

The project integrates seven general-purpose frameworks to investigate complementary approaches to statistical learning, numerical optimization, differentiable computation, model interpretation, and graph-based learning.

| Framework | Methodological Focus |
|:---|:---|
| **Scikit-learn** | Statistical learning, estimator development, feature transformations, model selection, and generalization |
| **XGBoost** | Gradient boosting, objective formulation, gradient and Hessian computation, and ensemble optimization |
| **LightGBM** | Histogram-based learning, leaf-wise tree construction, efficient data representation, and boosting methods |
| **SHAP** | Shapley value formulations, feature attribution, interaction analysis, and explanation reliability |
| **PyTorch** | Tensor computation, automatic differentiation, neural architectures, differentiable programming, and numerical optimization |
| **PyTorch Geometric** | Geometric deep learning, message passing, graph representation learning, and relational modeling |
| **DGL** | Graph computation, heterogeneous graph representations, message-passing operators, and graph sampling |

### Scientific Computing Foundation

The study builds upon prior practical experience with:

**NumPy · Pandas · SciPy · Matplotlib · Seaborn · Plotly**

NumPy, Pandas, SciPy, and Matplotlib provide the principal supporting functionality within the present computational workflow.

---

## Dataset Construction and Experimental Design

A custom, programmatically generated synthetic dataset provides a controlled computational environment for the integrated study of the seven frameworks.

The dataset represents an interconnected industrial system comprising 120 simulated machines observed hourly over a period of 180 days. Its construction incorporates nonlinear sensor relationships, machine-specific operating conditions, temporal dependencies, neighboring-system interactions, and predefined graph connectivity.

The simulated observations include energy consumption, operational measurements, fault events, and time-dependent system behavior. Associated textual and image representations are generated using consistent machine and temporal identifiers.

### Data Representations

| Modality | Computational Representation |
|:---|:---|
| Tabular | Numerical and categorical operating measurements |
| Temporal | Sequential observations and time-dependent system behavior |
| Textual | Synthetic operational and maintenance descriptions |
| Visual | Synthetically generated image representations |
| Graph | Machine connectivity and relational dependencies |
| Multimodal | Associated representations across multiple data modalities |

Controlled missingness, measurement noise, outliers, inconsistent observations, duplicate records, and temporal distribution shifts are introduced to investigate data preprocessing, robustness, and generalization.

The experimental design includes future-horizon prediction tasks, chronological data partitioning, and separate evaluation on previously unseen machines.

This shared experimental environment enables systematic investigation of different algorithms and architectures without repeatedly introducing unrelated datasets and experimental assumptions.

The dataset is a methodological test environment rather than an experimentally validated industrial or materials science dataset.

---

## Mathematical and Computational Scope

The study investigates computational methods through mathematical formulation, practical implementation, numerical verification, and comparative evaluation.

| Domain | Scope of Investigation |
|:---|:---|
| **Applied Mathematics** | Linear algebra, probability, statistics, differential calculus, and optimization |
| **Numerical Computation** | Matrix decompositions, sparse representations, numerical stability, and gradient verification |
| **Statistical Learning** | Regression, classification, clustering, kernel methods, dimensionality reduction, and uncertainty estimation |
| **Ensemble Learning** | Bagging, gradient boosting, objective functions, and model aggregation |
| **Differentiable Computation** | Tensor operations, computational graphs, automatic differentiation, and gradient-based optimization |
| **Neural Architectures** | Convolutional, recurrent, attention-based, generative, and self-supervised learning methods |
| **Graph Representation Learning** | Graph construction, message passing, graph convolution, attention, heterogeneous representations, and sampling |
| **Model Interpretability** | Shapley values, feature interactions, attribution consistency, and explanation reliability |
| **Computational Performance** | Memory representation, runtime analysis, profiling, and computational efficiency |

### Algorithmic Implementation and Numerical Verification

A central component of the project is the investigation of selected computational methods beyond their standard application programming interfaces.

The study includes:

- Implementation of statistical learning algorithms and custom estimators.
- Analytical derivation and finite-difference verification of gradients and Hessians.
- Construction of custom objective functions for gradient boosting.
- Explicit Shapley value computation and comparison with reference implementations.
- Development of differentiable operators, neural network modules, and optimization methods.
- Implementation of graph aggregation and message-passing mechanisms.
- Numerical comparison of custom and established computational implementations.
- Assessment of predictive performance, numerical consistency, runtime, and memory behavior.

The purpose of these investigations is to understand how mathematical assumptions and implementation decisions influence the accuracy, stability, generalization, and computational efficiency of learning algorithms.

---

## Reproducibility and Computational Integrity

The experimental workflow emphasizes methodological consistency, numerical correctness, and transparent computational documentation.

| Principle | Computational Practice |
|:---|:---|
| Data provenance | Programmatic generation, dataset manifests, and integrity verification |
| Experimental consistency | Controlled random seeds and documented software environments |
| Data integrity | Explicit feature eligibility and prevention of information leakage |
| Generalization | Chronological partitions and evaluation on unseen entities |
| Numerical verification | Analytical derivatives, finite-difference checks, and implementation equivalence tests |
| Comparative evaluation | Matched experimental configurations and reference implementations |
| Experimental continuity | Preservation of datasets, model checkpoints, and computational artifacts |

### Execution

The notebooks are designed for sequential execution in Google Colab.

Software requirements and environment configuration are documented within the notebook setup. Subsequent notebooks reuse datasets, model checkpoints, and experimental configurations established in preceding notebooks.

Persistent storage is required to maintain continuity across computational sessions. Selected graph-learning and distributed computing experiments depend on compatible software environments and available computational resources.

---

## Research Direction

My broader research interest lies at the intersection of computational materials science, scientific machine learning, numerical methods, and high-performance computing.

The present study establishes a general computational foundation before extending these methods toward atomistic representations, crystallographic structures, materials databases, and scientific simulation datasets.

Subsequent investigations will focus on the following materials-specific computational frameworks.

### Atomistic Modeling, Crystallography, and Materials Data

| Framework | Intended Area of Investigation |
|:---|:---|
| **ASE** | Atomistic modeling and computational simulation workflows |
| **pymatgen** | Crystal structure representation and computational materials analysis |
| **mp-api** | Retrieval and integration of computational materials data |
| **jarvis-tools** | Materials data processing, structural analysis, and computational representations |
| **crystal-toolkit** | Crystallographic visualization and structural exploration |
| **emmet-core** | Materials data schemas and structured scientific representations |

### Materials Representation and Predictive Modeling

| Framework | Intended Area of Investigation |
|:---|:---|
| **matminer** | Materials descriptors, featurization, and data-driven property prediction |
| **mastml** | Materials machine learning workflows and model evaluation |
| **automatminer** | Automated materials featurization and predictive modeling |
| **maml** | Machine learning methodologies for materials modeling |

### Computational Materials Benchmarking

| Framework | Intended Area of Investigation |
|:---|:---|
| **matbench** | Standardized materials property prediction benchmarks |
| **jarvis-leaderboard** | Comparative assessment of computational materials methods |

These materials-specific frameworks constitute subsequent areas of investigation and are not dependencies of the present project.

### Long-Term Research Interests

- Computational Materials Science
- Materials Informatics
- Scientific Machine Learning
- Atomistic and Crystal Graph Representation Learning
- Data-Driven Structure–Property Relationships
- Density Functional Theory and Molecular Dynamics Data Integration
- High-Performance Scientific Computing
- Computational Method and Scientific Software Development
- Autonomous Materials Discovery

My long-term research objective is to investigate the integration of atomistic representations, physics-based simulation data, graph-based learning, numerical algorithms, and high-performance computing for computational materials modeling and autonomous materials discovery.

---

## Complementary Study in High-Performance Computing

In parallel with this project, I am developing proficiency in CUDA C++, parallel algorithms, memory architecture, and high-performance computing.

The complementary study addresses computational performance from the perspective of algorithm design, memory organization, parallel execution, and numerical implementation.

**Related repository:**

[CUDA C++ for High-Performance Computing](https://github.com/liladiptojoy/CUDA-CPP-for-HPC)

Together, these studies address two complementary dimensions of computational method development: the mathematical foundations of learning algorithms and the efficient implementation of numerical computation.

---

## Technical Documentation

- [Scikit-learn](https://scikit-learn.org/stable/)
- [XGBoost](https://xgboost.readthedocs.io/)
- [LightGBM](https://lightgbm.readthedocs.io/)
- [SHAP](https://shap.readthedocs.io/)
- [PyTorch](https://pytorch.org/docs/stable/)
- [PyTorch Geometric](https://pytorch-geometric.readthedocs.io/)
- [Deep Graph Library](https://docs.dgl.ai/)

---

## Project Scope

This repository represents an ongoing computational study focused on developing mathematical understanding, algorithmic reasoning, implementation proficiency, and methodological preparation for research in computational materials science.

It does not present novel materials predictions or a completed scientific software framework. The emphasis is on establishing the computational capabilities necessary for subsequent independent scientific investigation.

---

<p align="center">
  <i>
    Mathematical Foundations · Computational Methods · Materials Science
  </i>
</p>
