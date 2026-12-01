<h1 align="center">
AI Foundations for Computational Materials Science
</h1>

<h3 align="center">
Mathematical and Algorithmic Foundations of Data-Driven Computational Methods
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/XGBoost-006600?style=flat-square" />
  <img src="https://img.shields.io/badge/LightGBM-228B22?style=flat-square" />
  <img src="https://img.shields.io/badge/SHAP-8247E5?style=flat-square" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch_Geometric-3C2179?style=flat-square" />
  <img src="https://img.shields.io/badge/DGL-00599C?style=flat-square" />
</p>

<p align="center">
  <i>Statistical Learning · Differentiable Programming · Graph Representation Learning · Scientific Computing</i>
</p>

---

## Overview

This repository documents an independent, project-based computational study of machine learning, deep learning, model interpretability, and graph representation learning as methodological foundations for computational materials science.

My background in experimental materials science, including materials synthesis and characterization, motivates my transition toward computational approaches to understanding structure–property relationships and materials behavior.

Building upon prior experience in scientific computing and fundamental knowledge of machine learning frameworks, I pursue a systematic study of their mathematical formulations, algorithmic mechanisms, numerical properties, and computational implementations.

The guiding principle is to understand the methods underlying scientific software before relying on specialized domain-specific abstractions. This study therefore emphasizes independent implementation, numerical verification, comparative experimentation, and computational efficiency within a unified project.

The broader objective is to establish the methodological foundation required for research in scientific machine learning, computational method development, and data-driven materials discovery.

---

## Computational Notebooks

| Notebook | Computational Focus | Google Colab |
|:---|:---|:---:|
| Part I | Mathematical foundations and core implementations | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](YOUR_LINK) |

The notebooks are organized as a continuous computational study, progressing from mathematical and algorithmic foundations toward integrated modeling, custom implementations, and computational engineering.

Implementations are documented and published progressively.

---

## Computational Frameworks

Seven general-purpose machine learning frameworks are studied within a shared computational environment, enabling complementary approaches to be examined through mathematical formulation, implementation, and experimental evaluation.

| Framework | Methodological Focus |
|:---|:---|
| **Scikit-learn** | Statistical learning, estimator design, feature transformations, model selection, and generalization |
| **XGBoost** | Gradient-based ensemble methods, objective formulation, second-order optimization, and boosting algorithms |
| **LightGBM** | Histogram-based learning, tree optimization, efficient data representation, and ensemble modeling |
| **SHAP** | Shapley value formulations, feature attribution, interaction effects, and explanation reliability |
| **PyTorch** | Differentiable programming, automatic differentiation, tensor computation, neural architectures, and optimization |
| **PyTorch Geometric** | Geometric deep learning, graph representations, message passing, and relational learning |
| **DGL** | Graph computation, message-passing operators, heterogeneous graphs, and scalable graph learning |

### Scientific Computing Foundation

The study builds upon an established foundation in numerical computing, scientific data processing, and visualization.

**NumPy · Pandas · SciPy · Matplotlib · Seaborn · Plotly**

NumPy, Pandas, SciPy, and Matplotlib provide the principal supporting scientific computing functionality within the present project.

---

## Dataset and Experimental Design

A programmatically generated synthetic industrial system provides a controlled environment for investigating the computational methods studied throughout the project.

The system represents 120 interconnected machines observed hourly over 180 simulated days. Its construction incorporates nonlinear operating relationships, temporal dependencies, measurement variability, heterogeneous conditions, and predefined relational structures.

Associated textual and image representations are generated using consistent machine-day identifiers, enabling the investigation of multiple learning paradigms within a common experimental setting.

| Representation | Experimental Purpose |
|:---|:---|
| Tabular | Statistical learning and predictive modeling |
| Temporal | Sequential modeling and forecasting |
| Textual | Language representation and classification |
| Image | Visual representation learning |
| Graph | Relational modeling and message passing |
| Multimodal | Integration of complementary data representations |

Controlled missingness, noise, outliers, and data inconsistencies provide additional settings for investigating preprocessing strategies, model robustness, and generalization.

The common dataset establishes continuity across the computational study while reducing unnecessary variation arising from unrelated datasets and experimental configurations.

This is a synthetic methodological test environment, not an experimentally validated industrial or materials science dataset.

---

## Mathematical and Computational Scope

The study examines the relationship between mathematical formulation, algorithmic implementation, and computational behavior.

| Domain | Scope |
|:---|:---|
| **Applied Mathematics** | Linear algebra, probability, statistical inference, differential calculus, and optimization |
| **Numerical Methods** | Matrix decompositions, numerical stability, sparse representations, gradient and Hessian verification |
| **Statistical Learning** | Regression, classification, clustering, dimensionality reduction, kernel methods, and uncertainty estimation |
| **Ensemble Methods** | Bagging, gradient boosting, objective functions, and model aggregation |
| **Differentiable Computing** | Tensor operations, automatic differentiation, computational graphs, and gradient-based optimization |
| **Neural Architectures** | Convolutional, recurrent, attention-based, generative, and self-supervised models |
| **Graph Representation Learning** | Graph construction, message passing, graph convolution, attention, sampling, and heterogeneous representations |
| **Model Interpretability** | Shapley value computation, feature interactions, attribution stability, and explanation consistency |
| **Computational Engineering** | Custom estimators, neural modules, objective functions, optimization methods, and graph operators |
| **Performance Analysis** | Memory representation, computational profiling, runtime assessment, and algorithmic efficiency |

### Implementation and Numerical Verification

Selected computational methods are investigated beyond their high-level interfaces through:

- Independent implementation of statistical learning algorithms and estimators.
- Derivation and finite-difference verification of gradients and Hessians.
- Custom objective functions for gradient boosting methods.
- Explicit computation of Shapley values and comparison with established implementations.
- Custom differentiable operators, neural modules, and optimization methods.
- Implementation of graph aggregation and message-passing mechanisms.
- Comparison of numerical outputs, gradients, memory consumption, and computational performance.

The emphasis is on understanding the conditions under which computational methods remain mathematically consistent, numerically reliable, and computationally efficient.

---

## Reproducibility and Computational Integrity

The experimental workflow is structured around reproducible computation and transparent methodological assessment.

| Principle | Computational Practice |
|:---|:---|
| Data provenance | Programmatic generation, dataset manifests, and integrity checks |
| Experimental consistency | Controlled random seeds and persistent configurations |
| Generalization | Structured training, validation, and test partitions |
| Numerical correctness | Analytical and numerical equivalence tests |
| Comparative evaluation | Consistent evaluation protocols and baseline comparisons |
| Computational assessment | Runtime, memory, and numerical behavior |
| Experimental continuity | Preservation of datasets, configurations, and model artifacts |

The notebooks are designed for sequential execution in Google Colab. Subsequent implementations depend on datasets and computational artifacts established in earlier notebooks.

Persistent project state is maintained within a shared `AI_Master` directory. Software compatibility and runtime requirements are documented within the notebook setup.

Selected graph-learning and distributed computing experiments are conditional on compatible dependencies and available computational resources.

---

## Research Direction

The present study constitutes a methodological foundation for subsequent work in computational materials science.

Rather than treating specialized materials informatics software as a substitute for fundamental computational understanding, future investigations will build upon the mathematical, algorithmic, and programming capabilities developed through this project.

### Atomistic Modeling and Materials Data Infrastructure

| Framework | Intended Research Scope |
|:---|:---|
| ASE | Atomistic representations and simulation workflows |
| pymatgen | Crystallographic analysis and materials structure representation |
| mp-api | Access to computational materials databases |
| jarvis-tools | Materials data analysis and computational representations |
| crystal-toolkit | Crystal structure visualization and analysis |
| emmet-core | Materials data schemas and structured scientific information |

### Materials Representation and Predictive Modeling

| Framework | Intended Research Scope |
|:---|:---|
| matminer | Materials descriptors and feature representation |
| mastml | Materials machine learning workflows |
| automatminer | Automated materials featurization and model selection |
| maml | Machine learning methodologies for materials modeling |

### Materials Machine Learning Benchmarking

| Framework | Intended Research Scope |
|:---|:---|
| matbench | Standardized materials property prediction benchmarks |
| jarvis-leaderboard | Comparative evaluation of materials modeling methods |

These frameworks represent subsequent research directions and are not dependencies of the present computational study.

### Long-Term Research Interests

- Computational Materials Science and Materials Informatics
- Scientific Machine Learning
- Atomistic and Crystal Graph Representation Learning
- Data-Driven Structure–Property Relationships
- Integration of Density Functional Theory and Molecular Dynamics Data
- High-Performance Scientific Computing
- Computational Method and Scientific Software Development
- Autonomous Materials Discovery

My long-term research interest lies in developing computational approaches that integrate atomistic representations, scientific machine learning, numerical algorithms, and high-performance computing for materials modeling and discovery.

---

## Complementary Study in High-Performance Computing

The development of computationally effective scientific methods requires attention not only to predictive capability but also to numerical algorithms, memory representation, parallel computation, and implementation efficiency.

In parallel with this study, I am developing computational proficiency in CUDA C++, parallel algorithms, memory architecture, and high-performance computing.

**Related Repository:**

[CUDA C++ for High-Performance Computing](https://github.com/liladiptojoy/CUDA-CPP-for-HPC)

Together, these studies address complementary aspects of computational method development: mathematical modeling, algorithmic implementation, and computational performance.

---

## Technical References

- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [XGBoost Documentation](https://xgboost.readthedocs.io/)
- [LightGBM Documentation](https://lightgbm.readthedocs.io/)
- [SHAP Documentation](https://shap.readthedocs.io/)
- [PyTorch Documentation](https://pytorch.org/docs/stable/)
- [PyTorch Geometric Documentation](https://pytorch-geometric.readthedocs.io/)
- [DGL Documentation](https://docs.dgl.ai/)

---

## Academic Scope

This repository is an ongoing independent computational study intended to develop methodological understanding, implementation capability, and preparation for research in computational materials science.

It does not claim novel algorithm development, experimentally validated materials predictions, or a completed scientific software framework.

---

<p align="center">
  <i>
    Mathematical Understanding · Algorithmic Reasoning · Computational Implementation · Scientific Discovery
  </i>
</p>
