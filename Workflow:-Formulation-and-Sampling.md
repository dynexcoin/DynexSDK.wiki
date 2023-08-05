This section provides a high-level description of how you solve problems using the Dynex Neuromorphic Computing Platform.

The two main steps of solving problems using quantum computers are:

## 1. Formulate your problem as an objective function

Objective (cost) functions are mathematical expressions of the problem to be optimized; for neuromorphic computing, these are quadratic models that have lowest values (energy) for good solutions to the problems they represent.

## 2. Find good solutions by sampling

Samplers are processes that sample from low-energy states of objective functions. Find good solutions by submitting your quadratic model to the Dynex Neuromorphic Computing Platform.

# Objective Functions

To express a problem for the Dynex Platform in a form that enables solution by minimization, you need an objective function, a mathematical expression of the energy of a system. The energy is a function of voltages on the (simulated) neuromorphic chips. For most problems, the lower the energy of the objective function, the better the solution. Sometimes any low-energy state is an acceptable solution to the original problem; for other problems, only optimal solutions are acceptable. The best solutions typically correspond to the global minimum energy in the solution space.

# Quadratic Models

To express your problem as an objective function and submit to the Dynex Platform for solution, you typically use one of the quadratic models provided by [dimod](https://github.com/dwavesystems/dimod) or [PyQUBO](https://pyqubo.readthedocs.io/en/latest/):

- [Binary Quadratic Models](https://docs.ocean.dwavesys.com/en/stable/concepts/bqm.html#bqm-sdk) are unconstrained and have binary variables. BQMs are typically used for applications that optimize over decisions that could either be true (or yes) or false (no); for example, should an antenna transmit, or did a network node experience failure?

- [Constrained Quadratic Models](https://docs.ocean.dwavesys.com/en/stable/concepts/cqm.html#cqm-sdk) can be constrained and have integer and binary variables. CQMs are typically used for applications that optimize problems that might include real, integer and/or binary variables and one or more constraints.

- [Discrete Quadratic Models](https://docs.ocean.dwavesys.com/en/stable/concepts/dqm.html#dqm-sdk) are unconstrained and have discrete variables. DQMs are typically used for applications that optimize over several distinct options; for example, which shift should employee X work, or should the state on a map be coloured red, blue, green or yellow?

## Dimod: A Shared API for QUBO/Ising Samplers
Dimod is a shared API for samplers. It provides classes for quadratic models—such as the binary quadratic model (BQM) class that contains Ising and QUBO models used by samplers such as the Dynex Neuromorphic Platform or the D-Wave system—and higher-order (non-quadratic) models, reference examples of samplers and composed samplers and abstract base classes for constructing new samplers and composed samplers:

- [Dimod documentation](https://docs.ocean.dwavesys.com/en/stable/docs_dimod/)

### PyQUBO: QUBOs or Ising Models from Flexible Mathematical Expressions
PyQUBO allows you to create QUBOs or Ising models from flexible mathematical expressions easily. It is Python based (C++ backend), fully integrated with Ocean SDK, supports automatic validation of constraints and features placeholder for parameter tuning.

- [PyQUBO documentation](https://pyqubo.readthedocs.io/)

# Sampler

Samplers are processes that sample from low-energy states of objective functions. Having formulated an objective function that represents your problem (typically as a quadratic model, you sample it for solutions. The Dynex SDK provides a neuromorphic sampler to run on the Dynex platform or locally on your GPU for testing purposes.

# Simple Sampling Examples

To get familiar with the computing possibilities on the Dynex Platform, we have prepared a number of Python Jupyter Notebooks. Here are some of our beginner guides demonstrating the use of the Dynex SDK:

- [Example: Computing on the Dynex Platform with Python - BQM](https://github.com/dynexcoin/DynexSDK/blob/main/beginners_guide_example_bqm.ipynb)
- [Example: Computing on the Dynex Platform with Python - BQM K4 Complete Graph](https://github.com/dynexcoin/DynexSDK/blob/main/beginners_guide_example_bqm_k4_complete_graph.ipynb)
- [Example: Computing on the Dynex Platform with Python - Logic Gates](https://github.com/dynexcoin/DynexSDK/blob/main/beginners_guide_example_logic_gates.ipynb)
- [Example: Computing on the Dynex Platform with Python - QUBO](https://github.com/dynexcoin/DynexSDK/blob/main/beginners_guide_example_QUBO.ipynb)
- [Example: Computing on the Dynex Platform with Python - Anti-crossing problem](https://github.com/dynexcoin/DynexSDK/blob/main/beginners_guide_example_anti_crossing_clique.ipynb)
- [Example: Computing on the Dynex Platform with Python - Maximum Independent Set](https://github.com/dynexcoin/DynexSDK/blob/main/beginners_guide_example_MIS.ipynb)
- [Example: Computing on the Dynex Platform with Python - SAT](https://github.com/dynexcoin/DynexSDK/blob/main/beginners_guide_example_SAT.ipynb)
- [Example: Computing on the Dynex Platform with Python - NAE3SAT](https://github.com/dynexcoin/DynexSDK/blob/main/beginners_guide_example_random_nae3sat.ipynb)

