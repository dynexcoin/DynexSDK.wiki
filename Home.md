# Getting Started with the Dynex SDK
Introduces the Dynex Neuromorphic Computing Platform and the Dynex SDK, describes the basics of how it works, and explains with simple examples how to use it to solve problems and how to use it for Machine Learning.

- [Welcome to the Dynex Platform](https://github.com/dynexcoin/DynexSDK/wiki/Welcome-to-the-Dynex-Platform)
- [Workflow: Formulation and Sampling](https://github.com/dynexcoin/DynexSDK/wiki/Workflow:-Formulation-and-Sampling)
- [What is Neuromorphic Computing?](https://github.com/dynexcoin/DynexSDK/wiki/What-is-Neuromorphic-Computing%3F)
- [Solving Problems With the Dynex SDK](https://github.com/dynexcoin/DynexSDK/wiki/Solving-Problems-with-the-Dynex-SDK)
- [Simple Sampling Examples](https://github.com/dynexcoin/DynexSDK/wiki/Simple-Sampling-Examples)
- [Appendix: Next Learning Steps](https://github.com/dynexcoin/DynexSDK/wiki/Appendix:-Next-Learning-Steps)

# Using the Dynex SDK 
Introduces the Dynex SDK and provides references to usage information. The Dynex Platform is intended to solve arbitrary application problems formulated as quadratic models. Problems submitted directly to the Dynex Platform are in the **binary quadratic model** (BQM) format, unconstrained with binary-valued variables and structured for the topology of the Dynex Chips. They also accept arbitrarily structured quadratic models (QM), constrained or unconstrained, with real, integer, and binary variables. The Dynex Platform, which implement state-of-the-art neuromorphic computations, is designed to accommodate even very large problems.

- [Installing the Dynex SDK](https://github.com/dynexcoin/DynexSDK/wiki/Installing-the-Dynex-SDK)
- [License](https://github.com/dynexcoin/DynexSDK/wiki/License)
- [Example Usage](https://github.com/dynexcoin/DynexSDK/wiki/Example-Usage)

# Sampler Properties and Parameters
This guide details limitations on problem size, the range of time allowed for solving problems, etc and input arguments that enable you to configure execution.

- [Defining a Model](https://github.com/dynexcoin/DynexSDK/wiki/Defining-a-Model)
- [Sampling Models](https://github.com/dynexcoin/DynexSDK/wiki/Sampling-Models)
- [Parallel Sampling](https://github.com/dynexcoin/DynexSDK/wiki/Parallel-Sampling)

# Problem-Solving Handbook
Provides advanced guidance on using the Dynex Platform, in particular the Dynex SDK. It lists, explains, and demonstrates techniques of problem formulation and configuring parameters to optimize performance.

# Neuromorphic Machine Learning
Demonstrates various examples of neuromorphic enhanced Machine Learning techniques, for example Quantum-Boltzmann-Machines (QRBMs), Quantum-Support-Vector-Machines (QSVM) or feature optimisation with QBoost.

# Dynex PyTorch Library
Details how to work with Dynex Neuromorphic torch layers, which can be used in any NN model, in PyTorch. Examples include hybrid models, neuromorphic-, transfer- and federated-learning.

# Dynex Scikit-Learn Plugin
This package provides a scikit-learn transformer for feature selection using the Dynex Neuromorphic Computing Platform. It is built to integrate seamlessly with scikit-learn, an industry-standard, state-of-the-art ML library for Python. This plug-in makes it easier to use the Dynex platform for the feature selection piece of ML workflows. Feature selection – a key building block of machine learning – is the problem of determining a small set of the most representative characteristics to improve model training and performance in ML. With this new plug-in, ML developers need not be experts in optimization or hybrid solving to get the business and technical benefits of both. Developers creating feature selection applications can build a pipeline with scikit-learn and then embed the Dynex Platform into this workflow more easily and efficiently. ​The package's main class, SelectFromQuadraticModel, can be used in any existing sklearn pipeline.

