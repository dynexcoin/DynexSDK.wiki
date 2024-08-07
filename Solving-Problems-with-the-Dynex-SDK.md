The [What is Neuromorphic Quantum Computing?](https://github.com/dynexcoin/DynexSDK/wiki/What-is-Neuromorphic-Computing%3F) chapter explained how the Dynex Platform uses neuromorphic computing to find the minimum of an energy landscape defined by the biases and couplings applied to its qubits in the form of a problem Hamiltonian. As described in the [Workflow: Formulation and Sampling](https://github.com/dynexcoin/DynexSDK/wiki/Workflow:-Formulation-and-Sampling) chapter, to solve a problem by sampling, you formulate an objective function such that when the solver finds its minimum, it is finding solutions to your problem.

This chapter shows how you formulate your objective as the problem Hamiltonian of the Dynex Platform by defining the linear and quadratic coefficients of a binary quadratic model (BQM) that maps those values to Dynex Chips on the Dynex Platform.

# Binary Quadratic Models
For the Dynex Platform, two formulations for objective functions are the [Ising Model](https://en.wikipedia.org/wiki/Ising_model) and [QUBO](https://en.wikipedia.org/wiki/Quadratic_unconstrained_binary_optimization). Both these formulations are binary quadratic models and conversion between them is trivial

> [Appendix: Next Learning Steps](https://github.com/dynexcoin/DynexSDK/wiki/Appendix:-Next-Learning-Steps) provides information on the differences and conversion between the two formulations.

# Ising Model
The Ising model is traditionally used in statistical mechanics. Variables are “spin up” (↑) and “spin down” (↓), states that correspond to +1 and −1 values. Relationships between the spins, represented by couplings, are correlations or anti-correlations. The objective function expressed as an Ising model is as follows:

![Ising Model](https://github.com/dynexcoin/DynexSDK/blob/main/img/ising_model.png)

where the linear coefficients corresponding to qubit biases are ℎ𝑖, and the quadratic coefficients corresponding to coupling strengths are 𝐽𝑖,𝑗.

# QUBO
QUBO problems are traditionally used in computer science, with variables taking values 1 (TRUE) and 0 (FALSE).

A QUBO problem is defined using an upper-diagonal matrix 𝑄, which is an 𝑁 x 𝑁 upper-triangular matrix of real weights, and 𝑥, a vector of binary variables, as minimizing the function

![Qubo Function](https://github.com/dynexcoin/DynexSDK/blob/main/img/qubo1.png)

where the diagonal terms 𝑄𝑖,𝑖 are the linear coefficients and the nonzero off-diagonal terms 𝑄𝑖,𝑗 are the quadratic coefficients.

This can be expressed more concisely as

![Qubo Function 2](https://github.com/dynexcoin/DynexSDK/blob/main/img/qubo2.png)

In scalar notation, used throughout most of this document, the objective function expressed as a QUBO is as follows:

![Qubo Function (scalar)](https://github.com/dynexcoin/DynexSDK/blob/main/img/qubo3.png)

> Note: Quadratic unconstrained binary optimization problems—QUBOs—are unconstrained in that there are no constraints on the variables other than those expressed in Q.

# Problem-Solving Process
In summary, to solve a problem on the Dynex Platform, you formulate the problem as an objective function, usually in Ising or QUBO format. Low energy states of the objective function represent good solutions to the problem. Because you can represent the objective function as a graph, you can map it to the Dynex Chips. The Dynex Platform uses the simulation of physical neuromorphic Dynex chips to seek the minimum of the resulting energy landscape, which corresponds to the solution of your problem.

Next: [Simple Sampling Examples](https://github.com/dynexcoin/DynexSDK/wiki/Simple-Sampling-Examples)