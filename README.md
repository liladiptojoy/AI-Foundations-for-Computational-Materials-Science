<h1 align="center">
AI Foundations for Computational Materials Science
</h1>

<h3 align="center">
Mathematical Foundations · Algorithmic Implementation · Scientific Machine Learning
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/XGBoost-006600?style=for-the-badge" />
  <img src="https://img.shields.io/badge/LightGBM-228B22?style=for-the-badge" />
  <img src="https://img.shields.io/badge/SHAP-8247E5?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch_Geometric-3C2179?style=for-the-badge" />
  <img src="https://img.shields.io/badge/DGL-00599C?style=for-the-badge" />
</p>

<p align="center">
  <b>Machine Learning · Deep Learning · Explainable AI · Graph Representation Learning</b>
</p>

---

## Overview

This repository documents an independent, project-based study of general-purpose machine learning and deep learning frameworks, undertaken to develop the mathematical, algorithmic, and computational foundations necessary for research in computational materials science.

As a Materials Science and Engineering graduate from the University of Rajshahi with a background in experimental materials research, I am extending my scientific computing experience toward data-driven computational methods.

Building upon prior knowledge of scientific Python and fundamental machine learning concepts, this study integrates seven principal computational frameworks within a shared, programmatically generated experimental environment.

The emphasis is on understanding the mathematical formulations, algorithmic principles, numerical behavior, and implementation details underlying computational methods rather than relying exclusively on high-level library interfaces.

The long-term objective is to develop the computational expertise necessary to investigate, adapt, and develop scientific methods for materials modeling, property prediction, and data-driven materials discovery.

---

## Computational Notebooks

| Notebook | Computational Focus | Google Colab |
|:---|:---|:---:|
| Part I | Mathematical foundations and core implementations | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](YOUR_LINK) |

The notebooks constitute a continuous computational study, with successive implementations building upon a shared dataset, experimental configuration, and computational artifacts.

Notebooks are published progressively as the study develops.

---

## Computational Frameworks

### Core Machine Learning and Deep Learning Frameworks

The study integrates seven general-purpose AI libraries to investigate complementary computational approaches within a unified project.

| Framework | Computational Focus |
|:---|:---|
| **Scikit-learn** | Statistical learning, preprocessing, predictive modeling, model selection, and estimator development |
| **XGBoost** | Gradient boosting, objective optimization, ensemble learning, and custom training interfaces |
| **LightGBM** | Histogram-based learning, gradient boosting, memory-efficient computation, and model optimization |
| **SHAP** | Shapley-based feature attribution, model interpretability, interaction analysis, and explanation reliability |
| **PyTorch** | Differentiable programming, neural architectures, automatic differentiation, and numerical optimization |
| **PyTorch Geometric** | Geometric deep learning, message passing, graph representation learning, and graph neural architectures |
| **DGL** | Graph computation, heterogeneous graph learning, message-passing operations, and graph sampling |

### Scientific Computing Foundation

This study builds upon prior experience with the scientific Python ecosystem.

| Library | Area of Application |
|:---|:---|
| NumPy | Numerical computing and linear algebra |
| Pandas | Scientific data processing and analysis |
| SciPy | Numerical methods, statistics, and scientific computation |
| Matplotlib | Scientific visualization |
| Seaborn | Statistical visualization |
| Plotly | Interactive scientific visualization |

NumPy, Pandas, SciPy, and Matplotlib provide principal supporting functionality within the current computational study.

---

## Dataset and Experimental Design

A programmatically generated synthetic industrial dataset serves as the common experimental foundation of this project.

The simulated system represents 120 interconnected industrial machines operating over 180 days, with hourly observations and associated daily textual and image representations.

The dataset incorporates heterogeneous operating conditions, temporal dependencies, nonlinear relationships, measurement variability, and predefined graph connectivity.

Its purpose is to establish a controlled computational environment in which different learning algorithms, neural architectures, and graph-based methods can be implemented, investigated, and evaluated.

### Dataset Representation

| Data Modality | Representation |
|:---|:---|
| Tabular | Numerical and categorical operating measurements |
| Temporal | Sequential observations and time-dependent behavior |
| Textual | Synthetic maintenance and inspection reports |
| Image | Synthetically generated visual patterns |
| Graph | Machine connectivity and relational dependencies |
| Multimodal | Associated representations across different data modalities |

### Experimental Methodology

- Programmatic dataset generation and data provenance
- Data integrity assessment and controlled corruption
- Missing values, measurement noise, outliers, and inconsistencies
- Feature engineering and representation learning
- Training, validation, and test partitioning
- Regression, classification, ranking, and forecasting
- Supervised, unsupervised, and self-supervised learning
- Node-level, edge-level, and graph-level prediction
- Comparative model evaluation and interpretation
- Computational performance and numerical verification

The synthetic dataset is designed for methodological experimentation and computational training. It does not represent experimentally measured materials properties or physically validated industrial observations.

---

## Mathematical and Computational Scope

The project extends beyond conventional library usage to selected mathematical implementations, custom computational components, and systematic numerical experimentation.

| Domain | Scope of Study |
|:---|:---|
| **Applied Mathematics** | Linear algebra, probability, statistics, differentiation, and optimization |
| **Numerical Computing** | Matrix operations, numerical stability, sparse computation, and gradient verification |
| **Statistical Learning** | Regression, classification, clustering, dimensionality reduction, and uncertainty estimation |
| **Ensemble Learning** | Bagging, gradient boosting, stacking, and custom objective functions |
| **Deep Learning** | Neural architectures, automatic differentiation, optimization, attention mechanisms, and generative modeling |
| **Graph Learning** | Graph construction, message passing, graph convolution, graph attention, and heterogeneous representations |
| **Explainable AI** | Shapley values, feature attribution, interaction effects, and explanation consistency |
| **Computational Method Implementation** | Custom estimators, transformers, loss functions, optimizers, neural modules, and graph operators |
| **Computational Performance** | Memory management, computational profiling, numerical efficiency, and benchmarking |
| **Experimental Evaluation** | Model validation, statistical comparison, generalization, and reproducibility |

The methodological emphasis is on understanding how mathematical assumptions, algorithmic choices, and implementation decisions influence computational behavior and predictive performance.

---

## Verification and Reproducibility

The computational workflow emphasizes reproducibility, numerical correctness, and transparent experimental documentation.

- Controlled random seeds and documented software environments
- Consistent dataset generation and integrity verification
- Data provenance and preservation of computational artifacts
- Prevention of information leakage during model development
- Mathematical and numerical verification of selected implementations
- Comparison between custom implementations and established library methods
- Systematic assessment of predictive performance and computational behavior
- Transparent documentation of assumptions and limitations

### Execution Environment

The notebooks are designed for Google Colab using Python and compatible scientific computing environments.

The computational study follows a sequential execution structure. Subsequent notebooks reuse datasets, model artifacts, and experimental configurations generated in preceding notebooks.

Persistent project files are maintained within a shared `AI_Master` directory in Google Drive.

Certain graph-learning and distributed computing experiments require compatible software dependencies and appropriate runtime resources.

---

## Research Direction

The computational foundations developed through this study are intended to support subsequent research in computational materials science and materials informatics.

Future investigations will extend these general-purpose computational methods toward atomistic representations, crystal structures, materials databases, scientific simulation datasets, and structure–property relationships.

### Atomistic Modeling, Crystallography, and Materials Data

| Framework | Intended Area of Study |
|:---|:---|
| ASE | Atomistic modeling and computational simulation workflows |
| pymatgen | Crystal structure representation and materials analysis |
| mp-api | Materials database access and scientific data retrieval |
| jarvis-tools | Computational materials data processing and analysis |
| crystal-toolkit | Crystal structure visualization and interactive analysis |
| emmet-core | Materials data models and structured scientific representations |

### Materials Featurization and Machine Learning

| Framework | Intended Area of Study |
|:---|:---|
| matminer | Materials descriptors, featurization, and informatics |
| mastml | Materials machine learning workflows |
| automatminer | Automated materials featurization and predictive modeling |
| maml | Machine learning methods for materials modeling |

### Materials Machine Learning Benchmarking

| Framework | Intended Area of Study |
|:---|:---|
| matbench | Standardized materials property prediction benchmarks |
| jarvis-leaderboard | Comparative evaluation of computational materials methods |

These materials-specific frameworks represent subsequent areas of study and are not part of the current implementation.

### Long-Term Research Interests

- Computational Materials Science
- Materials Informatics
- Scientific Machine Learning
- Atomistic Representation Learning
- Crystal Graph Neural Networks
- Structure–Property Relationships
- Density Functional Theory and Molecular Dynamics Data Integration
- High-Performance Scientific Computing
- Computational Method and Scientific Software Development
- Autonomous Materials Discovery

The broader research objective is to investigate the integration of scientific machine learning, numerical methods, and high-performance computing for computational materials modeling and data-driven materials discovery.

---

## Complementary Computational Study

Alongside this project, I am developing proficiency in parallel programming, algorithmic implementation, memory management, and high-performance computing through an independent study of CUDA C++.

**Related Repository:**  
[CUDA C++ for High-Performance Computing](https://github.com/liladiptojoy/CUDA-CPP-for-HPC)

These complementary studies form part of a broader effort to establish the computational foundations required for scientific method development in materials science.

---

## References and Technical Documentation

The study is supported by established computational methods and official framework documentation.

- [Scikit-learn](https://scikit-learn.org/stable/)
- [XGBoost](https://xgboost.readthedocs.io/)
- [LightGBM](https://lightgbm.readthedocs.io/)
- [SHAP](https://shap.readthedocs.io/)
- [PyTorch](https://pytorch.org/docs/stable/)
- [PyTorch Geometric](https://pytorch-geometric.readthedocs.io/)
- [Deep Graph Library](https://docs.dgl.ai/)
- [NumPy](https://numpy.org/doc/)
- [Pandas](https://pandas.pydata.org/docs/)
- [SciPy](https://docs.scipy.org/doc/scipy/)
- [Matplotlib](https://matplotlib.org/stable/)

This repository represents an ongoing independent computational study rather than a completed materials discovery system or a validated scientific software package.

Constructive academic and technical feedback is welcome.

---

<p align="center">
  <i>
  From mathematical and algorithmic foundations to computational method development in materials science.
  </i>
</p>
