Below a list of 112 optimization problems and a reference to the QUBO formulation of each problem is shown as examples which can be used on the Dynex neuromorphic computing platform. While a lot of these problems are classical optimization problems from mathematics (also mostly NP-hard problems), there are interestingly already formulations for Machine Learning, such as the L1 norm or linear regression. Graph based optimization problems often encode the graph structure (adjacency matrix) in the QUBO, while others, such as Number Partitioning or Quadratic Assignment encode the problem matrices s.t. a non-linear system of equations can be found in the QUBO. The quadratic unconstrained binary optimization (QUBO) problem itself is a NP-hard optimization problem that is solved by finding the ground state of the corresponding Hamiltonian on a Quantum Annealer. The ground state is found by adiabatically evolving from an initial Hamiltonian with a well-known ground state to the problem Hamiltonian.

This is by no means the definite list of all QUBO formulations out there. This list will grow over time.

For 20 of these problems the QUBO formulation is implemented using Python (including unittests) in the QUBO-NN project. The Github can be found [here](https://github.com/dynexcoin/qubo-nn).


Problem | QUBO formulation
-- | --
Number Partitioning (NP) | Glover et al.<sup>2
Maximum Cut (MC) | Glover et al.<sup>2
Minimum Vertex Cover (MVC) | Glover et al.<sup>2
Set Packing (SP) | Glover et al.<sup>2
Set Partitioning (SPP) | Glover et al.<sup>2
Maximum 2-SAT (M2SAT) | Glover et al.<sup>2
Maximum 3-SAT (M3SAT) | Dinneen et al.<sup>9
Graph Coloring (GC) | Glover et al.<sup>2
General 0/1 Programming (G01P) | Glover et al.<sup>2
Quadratic Assignment (QA) | Glover et al.<sup>2
Quadratic Knapsack (QK) | Glover et al.<sup>2
Graph Partitioning | Lucas<sup>7
Decisional Clique Problem | Lucas<sup>7
Maximum Clique Problem | Chapuis<sup>19
Binary Integer Linear Programming | Lucas<sup>7
Exact Cover | Lucas<sup>7
3SAT | Lucas<sup>7
Maximal Independent Set | Djidjev et al.<sup>8
Minimal Maximal Matching | Lucas<sup>7
Set Cover | Lucas<sup>7
Knapsack with Integer Weights | Lucas<sup>7
Clique Cover | Lucas<sup>7
Job Sequencing Problem | Lucas<sup>7
Hamiltonian Cycles Problem | Lucas<sup>7
Minimal Spanning Tree | Lucas<sup>7
Steiner Trees | Lucas<sup>7
Directed Feedback Vertex Set | Lucas<sup>7
Undirected Feedback Vertex Set | Lucas<sup>7
Feedback Edge Set | Lucas<sup>7
Traveling Salesman (TSP) | Lucas<sup>7
Traveling Salesman with Time Windows (TSPTW) | Papalitsas et al.<sup>1</sup>, Salehi et al.<sup>67
Graph Isomorphism | Calude et al.<sup>4
Subgraph Isomorphism | Calude et al.<sup>4
Induced Subgraph | Calude et al.<sup>4
Capacitated Vehicle Routing (CVRP) | Irie et al.<sup>5</sup>, Feld et al.<sup>31
Multi-Depot Capacitated Vehicle Routing (MDCVRP) | Harikrishnakumar et al.<sup>6
L1 norm | Yokota et al.<sup>3
k-Medoids | Bauckhage1 et al.<sup>10
Contact Map Overlap Problem | Oliveira et al.<sup>11
Minimum Multicut Problem | Cruz-Santos et al.<sup>12
Broadcast Time Problem | Calude et al.<sup>13
Maximum Common Subgraph Isomorphism | Huang et al.<sup>14
Densest k-subgraph | Calude et al.<sup>15
Longest Path Problem | McCollum et al.<sup>16
Airport Gateway Assignment | Stollenwerk et al.<sup>18
Linear regression | Date et al.<sup>17
Support Vector Machine | Date et al.<sup>17
k-means clustering | Date et al.<sup>17
Eigencentrality | Prosper et al.<sup>20
Container Assignment Problem | Phillipson et al.<sup>21
k-colorable subgraph problem | Rodolfo et al.<sup>22
Routing and Wavelength Assignment with Protection | Oylum et al.<sup>23
Aircraft Loading Optimization | Giovanni et al.<sup>24
Linear least squares / system of linear equations | Ajinkya et al.<sup>25
Traffic Flow Optimization | Neukart et al.<sup>26
Permutation Synchronization | Tolga et al.<sup>27
Max-Flow Problem | Krauss et al.<sup>28
Network Shortest Path Problem | Krauss et al.<sup>29
Structural Isomer Search Problem | Terry et al.<sup>30
k-densest Common Sub-Graph Isomorphism | Huang et al.<sup>32
Community Detection | Negre et al.<sup>33
Nurse Scheduling problem | Ikeda et al.<sup>34
Aircraft Loading Optimization | Pilon et al.<sup>35
PageRank | Garnerone et al.<sup>36
Ramsey numbers | Gaitan et al.<sup>37
Generalized Ramsey numbers | Ranjbar et al.<sup>38
Transaction Settlement | Braine et al.<sup>39
Sensor placement problem in water distribution networks | Speziali et al.<sup>40
Fault Detection and Diagnosis of Graph-Based Systems | Perdomo-Ortiz et al.<sup>41
Bounded-Depth Steiner Trees | Liu et al.<sup>42
Graph Matching with Permutation Matrix Constraints | Benkner et al.<sup>43
Gaussian Process Variance Reduction | Bottarelli et al.<sup>44
Quantum Permutation Synchronization | Birdal et al.<sup>45
Unit Commitment Problem | Ajagekar et al.<sup>46
Heat Exchanger Network Synthesis | Ajagekar et al.<sup>46
Garden Optimization Problem | Calaza et al.<sup>47
Two-Dimensional Cutting Stock Problem | Arai et al.<sup>48
Labelled Maximum Weighted Common Subgraph | Hernandez et al.<sup>49
Maximum Weighted Co-k-plex | Hernandez et al.<sup>49
Molecular Similarity based on Graphs | Hernandez et al.<sup>49 (*)
Portfolio Optimization (Modern Portfolio Theory) | Palmer et al.<sup>51</sup>, Phillipson et al.<sup>52
Weighted Maximum Cut | Pelofske et al.<sup>53
Weighted Maximum Clique | Pelofske et al.<sup>53
Satellite Scheduling | Stollenwerk et al.<sup>54
Refinery Scheduling | Ossorio-Castillo et al. <sup>55
Job Shop Scheduling | Venturelli et al.<sup>56
Extended Job Shop Scheduling with Autonomous Ground Vehicles | Geitz et al.<sup>73
Parallel Flexible Job Shop Scheduling | Denkena et al.<sup>57
Bin Packing with Integer Weights | Lodewijks<sup>58 (alternative: ref)
Number Partitioning with m sets | Lodewijks<sup>58
Graph Partitioning with m sets | Lodewijks<sup>58
Subset Sum Problem | Lodewijks<sup>58
Numerical Three-Dimensional Matching | Lodewijks<sup>58
Social Workers Problem | Adelomou et al.<sup>59
EV-Bus Charging Scheduling Problem | Yu et al.<sup>61
Vehicle Routing Problem | Borowski et al.<sup>60
Robot Path Planning | Finžgar et al.<sup>62
Scheduling on Undirected Hamiltonian Paths | Rieffel et al.<sup>63
Market Graph Clustering | Hong et al.<sup>64
Balanced k-Means Clustering | Arthur et al.<sup>65
Distance-based Clustering in general | Matsumoto et al.<sup>66
Credit Scoring and Classification | Milne et al.<sup>68
Dynamic Portfolio Optimization | Mugel et al.<sup>69
Railway Dispatching and Conflict Management Optimization | Domino et al.<sup>70
Workflow Application Scheduling | Tomasiewicz et al.<sup>71
Mirrored Double Round-robin Tournament | Kuramata et al.<sup>72
Transaction Scheduling | Bittner et al.<sup>74
Transformation Estimation | Golyanik et al.<sup>75
Point Set Registration | Golyanik et al.<sup>75
Maximum Cardinality Matching | Vert et al.<sup>76
Multi-car Paint Shop Optimization | Yarkoni et al.<sup>77
Binary Paint Shop Problem | Streif et al.<sup>78


<p class="p1">(*) applied to Covid-19 by Jimenez-Guarde&#xF1;o et al.<a href="https://blog.xa0.de/post/List-of-QUBO-formulations/#fn:J21"><span class="s1">50</span></a></p>
<p class="p1">Note that a few of these references define Ising formulations and not QUBO formulations. However, these two formulations are very close to each other. As a matter of fact, converting from Ising to QUBO is as easy as setting&#xA0;a QUBO variable.</p>
<p class="p3"><br></p>
<ol class="ol1">
<li class="li4"><a href="https://www.preprints.org/manuscript/201909.0154/v1"><span class="s2">A QUBO Model for the Traveling Salesman Problem with Time Windows for Execution on the D-Wave</span></a><span class="s3">&#xA0;</span></li>
<li class="li4"><a href="https://arxiv.org/pdf/1811.11538.pdf"><span class="s2">A tutorial on Formulating and Using QUBO Models</span></a><span class="s3">&#xA0;</span></li>
<li class="li4"><a href="https://arxiv.org/pdf/2001.03715v2.pdf"><span class="s2">Derivation of QUBO formulations for sparse estimation</span></a><span class="s3">&#xA0;</span></li>
<li class="li4"><a href="https://researchspace.auckland.ac.nz/bitstream/handle/2292/31756/CDMTCS499.pdf?sequence=1"><span class="s2">QUBO Formulations for the Graph Isomorphism Problem and Related Problems</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1903.06322.pdf"><span class="s2">Quantum Annealing of Vehicle Routing Problem with Time, State and Capacity</span></a></li>
<li class="li4"><a href="https://arxiv.org/abs/2005.12478"><span class="s2">A Quantum Annealing Approach for Dynamic Multi-Depot Capacitated Vehicle Routing Problem</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1302.5843.pdf"><span class="s2">Ising formulations of many NP problems</span></a><span class="s3">&#xA0;</span></li>
<li class="li4"><a href="https://arxiv.org/pdf/1801.08653.pdf"><span class="s2">Efficient Combinatorial Optimization Using Quantum Annealing</span></a></li>
<li class="li4"><a href="https://canvas.auckland.ac.nz/courses/14782/files/574983/download?verifier=1xqRikUjTEBwm8PnObD8YVmKdeEhZ9Ui8axW8HwP&amp;wrap=1"><span class="s2">Maximum 3-SAT as QUBO</span></a></li>
<li class="li4"><a href="http://ceur-ws.org/Vol-2454/paper_39.pdf"><span class="s2">A QUBO Formulation of the k-Medoids Problem</span></a></li>
<li class="li4"><a href="https://www.worldscientific.com/doi/abs/10.1142/S0219749918400075"><span class="s2">QUBO formulation for the contact map overlap problem</span></a></li>
<li class="li4"><a href="https://www.mdpi.com/1099-4300/20/10/786/htm"><span class="s2">A QUBO Formulation of the Stereo Matching Problem for D-Wave Quantum Annealers</span></a></li>
<li class="li4"><a href="https://www.cs.auckland.ac.nz/~cristian/crispapers/DwaveAUC.pdf"><span class="s2">Solving the Broadcast Time Problem Using a D-wave Quantum Computer</span></a></li>
<li class="li4"><a href="https://link.springer.com/article/10.1007/s42979-020-00431-5"><span class="s2">A New QUBO Objective Function for Solving the Maximum Common Subgraph Isomorphism Problem Via Quantum Annealing</span></a></li>
<li class="li4"><a href="https://researchspace.auckland.ac.nz/bitstream/handle/2292/49489/540CDMTCSV2.pdf?sequence=1"><span class="s2">Quantum Solutions for Densest K-Subgraph Problems</span></a></li>
<li class="li4"><a href="https://www.sciencedirect.com/science/article/abs/pii/S030439752100092X#!"><span class="s2">QUBO formulations of the longest path problem</span></a></li>
<li class="li4"><a href="https://www.nature.com/articles/s41598-021-89461-4"><span class="s2">QUBO formulations for training machine learning models</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1811.09465.pdf"><span class="s2">Flight Gate Assignment with a Quantum Annealer</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1801.08649.pdf"><span class="s2">Finding Maximum Cliques on the D-Wave Quantum Annealer</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2105.00172.pdf"><span class="s2">A QUBO Formulation for Eigencentrality</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2007.01730.pdf"><span class="s2">Multimodal Container Planning: a QUBO Formulation and Implementation on a Quantum Annealer</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2101.09462.pdf"><span class="s2">Characterization of QUBO reformulations for the maximum k-colorable subgraph problem</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2008.11924.pdf"><span class="s2">Routing and Wavelength Assignment with Protection: A Quadratic Unconstrained Binary Optimization Approach</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2102.09621.pdf"><span class="s2">Aircraft Loading Optimization - QUBO models under multiple constraints</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1809.07649.pdf"><span class="s2">Analyzing the Quantum Annealing Approach for Solving Linear Least Squares Problems</span></a></li>
<li class="li4"><a href="https://www.frontiersin.org/articles/10.3389/fict.2017.00029/full"><span class="s2">Traffic Flow Optimization Using a Quantum Annealer</span></a></li>
<li class="li4"><a href="https://openaccess.thecvf.com/content/CVPR2021/papers/Birdal_Quantum_Permutation_Synchronization_CVPR_2021_paper.pdf"><span class="s2">Quantum Permutation Synchronization</span></a></li>
<li class="li4"><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9224181"><span class="s2">Solving the Max-Flow Problem on a Quantum Annealing Computer</span></a></li>
<li class="li4"><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9186612"><span class="s2">Solving the Network Shortest Path Problem on a Quantum Annealer</span></a></li>
<li class="li4"><a href="https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0226787"><span class="s2">Quantum isomer search</span></a></li>
<li class="li4"><a href="https://www.frontiersin.org/articles/10.3389/fict.2019.00013/full"><span class="s2">A Hybrid Solution Method for the Capacitated Vehicle Routing Problem Using a Quantum Annealer</span></a></li>
<li class="li4"><a href="https://ieeexplore.ieee.org/abstract/document/9411586/"><span class="s2">A QUBO Formulation For the K-densest Common Subgraph Isomorphism Problem Via Quantum Annealing</span></a></li>
<li class="li4"><a href="https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0227538"><span class="s2">Detecting multiple communities using quantum annealing on the D-Wave system</span></a></li>
<li class="li4"><a href="https://www.nature.com/articles/s41598-019-49172-3"><span class="s2">Application of Quantum Annealing to Nurse Scheduling Problem</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2102.09621.pdf"><span class="s2">Aircraft Loading Optimization - QUBO models under multiple constraints</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1109.6546.pdf"><span class="s2">Adiabatic quantum algorithm for search engine ranking</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1103.1345.pdf"><span class="s2">Ramsey numbers and adiabatic quantum computing</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1606.01078.pdf"><span class="s2">Generalized Ramsey numbers through adiabatic quantum optimization</span></a></li>
<li class="li4"><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9369145"><span class="s2">Quantum Algorithms for Mixed Binary Optimization Applied to Transaction Settlement</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2108.04075.pdf"><span class="s2">Solving Sensor Placement Problems In Real Water Distribution Networks Using Adiabatic Quantum Computation</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1406.7601.pdf"><span class="s2">A Quantum Annealing Approach for Fault Detection and Diagnosis of Graph-Based Systems</span></a></li>
<li class="li4"><a href="https://ieeexplore.ieee.org/abstract/document/9162395/"><span class="s2">Solving the Bounded-Depth Steiner Tree Problem using an Adiabatic Quantum Computer</span></a></li>
<li class="li4"><a href="http://gvv.mpi-inf.mpg.de/projects/QGM/data/SeelbachBenkner_etal.pdf"><span class="s2">Adiabatic quantum graph matching with permutation matrix constraints</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1901.10982.pdf"><span class="s2">A QUBO Model for Gaussian Process Variance Reduction</span></a></li>
<li class="li4"><a href="https://openaccess.thecvf.com/content/CVPR2021/papers/Birdal_Quantum_Permutation_Synchronization_CVPR_2021_paper.pdf"><span class="s2">Quantum Permutation Synchronization</span></a></li>
<li class="li4"><a href="https://www.sciencedirect.com/science/article/abs/pii/S0360544219308254"><span class="s2">Quantum computing for energy systems optimization: Challenges and opportunities</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2101.10827.pdf"><span class="s2">Garden optimization problems for benchmarking quantum annealers</span></a></li>
<li class="li4"><a href="https://www.mdpi.com/1999-4893/14/6/182/pdf"><span class="s2">A Study of Ising Formulations for Minimizing Setup Cost in the Two-Dimensional Cutting Stock Problem</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1601.06693.pdf"><span class="s2">A Novel Graph-based Approach for Determining Molecular Similarity</span></a></li>
<li class="li4"><a href="https://www.biorxiv.org/content/10.1101/2021.06.25.449609v1.full.pdf"><span class="s2">Drug repurposing based on a Quantum-Inspired method versus classical fingerprinting uncovers potential antivirals against SARS-CoV-2 including vitamin B12</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2106.06735.pdf"><span class="s2">Quantum Portfolio Optimization with Investment Bands and Target Volatility</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2012.01121.pdf"><span class="s2">Portfolio Optimisation Using the D-Wave Quantum Annealer</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2009.05008.pdf"><span class="s2">Advanced anneal paths for improved quantum annealing</span></a></li>
<li class="li4"><a href="https://elib.dlr.de/110044/1/43.pdf"><span class="s2">Experiences with Scheduling Problems on Adiabatic Quantum Computers</span></a></li>
<li class="li4"><a href="https://link.springer.com/article/10.1007/s11081-021-09662-8"><span class="s2">Optimization of a refinery scheduling process with column generation and a quantum annealer</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1506.08479.pdf"><span class="s2">Job Shop Scheduling Solver based on Quantum Annealing</span></a></li>
<li class="li4"><a href="https://www.sciencedirect.com/science/article/pii/S1755581721000432"><span class="s2">Quantum algorithms for process parallel flexible job shop scheduling</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1911.08043.pdf"><span class="s2">Mapping NP-hard and NP-complete optimisation problems to quadratic unconstrained binary optimisation problems.</span></a></li>
<li class="li4"><a href="https://www.scirp.org/journal/paperinformation.aspx?paperid=104037"><span class="s2">Formulation of the Social Workers&#x2019; Problem in Quadratic Unconstrained Binary Optimization Form and Solve It on a Quantum Computer</span></a></li>
<li class="li4"><a href="https://link.springer.com/chapter/10.1007/978-3-030-50433-5_42"><span class="s2">New Hybrid Quantum Annealing Algorithms for Solving Vehicle Routing Problem</span></a></li>
<li class="li4"><a href="https://www.frontiersin.org/articles/10.3389/fphy.2021.730685/full"><span class="s2">Applying the Hubbard-Stratonovich Transformation to Solve Scheduling Problems Under Inequality Constraints With Quantum Annealing</span></a></li>
<li class="li4"><a href="https://arxiv.org/abs/2202.03028"><span class="s2">QUARK: A Framework for Quantum Computing Application Benchmarking</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/1407.2887.pdf"><span class="s2">A case study in programming a quantum annealer for hard operational planning problems</span></a></li>
<li class="li4"><a href="https://www.mdpi.com/1911-8074/14/1/34"><span class="s2">Market Graph Clustering via QUBO and Digital Annealing</span></a></li>
<li class="li4"><a href="https://arxiv.org/abs/2008.04419"><span class="s2">Balanced k-Means Clustering on an Adiabatic Quantum Computer</span></a></li>
<li class="li4"><a href="https://www.nature.com/articles/s41598-022-06559-z"><span class="s2">Distance-based clustering using QUBO formulations</span></a></li>
<li class="li4"><a href="https://link.springer.com/article/10.1007/s11128-021-03405-5"><span class="s2">Unconstrained binary models of the travelling salesman problem variants for quantum optimization</span></a></li>
<li class="li4"><a href="http://1qbit.com/files/white-papers/1QBit-White-Paper-%E2%80%93-Optimal-Feature-Selection-in-Credit-Scoring-and-Classification-Using-a-Quantum-Annealer_-_2017.04.13.pdf"><span class="s2">Optimal feature selection in credit scoring and classification using a quantum annealer</span></a></li>
<li class="li4"><a href="https://journals.aps.org/prresearch/pdf/10.1103/PhysRevResearch.4.013006"><span class="s2">Dynamic portfolio optimization with real datasets using quantum processors and quantum-inspired tensor networks</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2010.08227.pdf"><span class="s2">Quantum computing approach to railway dispatching and conflict management optimization on single-track railway lines</span></a></li>
<li class="li4"><a href="https://link.springer.com/content/pdf/10.1007%2F978-3-030-50433-5_40.pdf"><span class="s2">Foundations for Workflow Application Scheduling on D-Wave System</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2110.07239.pdf"><span class="s2">Solving large break minimization problems ni a mirrored double round-robin tournament using quantum annealing</span></a></li>
<li class="li4"><a href="https://arxiv.org/pdf/2109.04830.pdf"><span class="s2">Solving the Extended Job Shop Scheduling Problem with AGVs &#x2013; Classical and Quantum Approaches</span></a></li>
<li class="li4"><a href="https://dl.acm.org/doi/pdf/10.1145/3410566.3410593"><span class="s2">Avoiding blocking by scheduling transactions using quantum annealing</span></a></li>
<li class="li4"><a href="https://vcai.mpi-inf.mpg.de/projects/CVPR20QA/Quantum_Approach.pdf"><span class="s2">A Quantum Computational Approach to Correspondence Problems on Point Sets</span></a></li>
<li class="li4"><a href="https://link.springer.com/article/10.1007/s42979-021-00483-1"><span class="s2">Benchmarking Quantum Annealing Against &#x201C;Hard&#x201D; Instances of the Bipartite Matching Problem</span></a></li>
<li class="li4"><a href="https://arxiv.org/abs/2109.07876"><span class="s2">Multi-car paint shop optimization with quantum annealing</span></a></li>
<li class="li4"><a href="https://arxiv.org/abs/2011.03403"><span class="s2">Beating classical heuristics for the binary paint shop problem with the quantum approximate optimization algorithm</span></a><span class="s3">&#xA0;</span></li>
</ol>
</body>
</html>
Below a list of 112 optimization problems and a reference to the QUBO formulation of each problem is shown. While a lot of these problems are classical optimization problems from mathematics (also mostly NP-hard problems), there are interestingly already formulations for Machine Learning, such as the L1 norm or linear regression. Graph based optimization problems often encode the graph structure (adjacency matrix) in the QUBO, while others, such as Number Partitioning or Quadratic Assignment encode the problem matrices s.t. a non-linear system of equations can be found in the QUBO. The quadratic unconstrained binary optimization (QUBO) problem itself is a NP-hard optimization problem that is solved by finding the ground state of the corresponding Hamiltonian on a Quantum Annealer. The ground state is found by adiabatically evolving from an initial Hamiltonian with a well-known ground state to the problem Hamiltonian.
This is by no means the definite list of all QUBO formulations out there. This list will grow over time.
For 20 of these problems the QUBO formulation is implemented using Python (including unittests) in the [QUBO-NN](https://blog.xa0.de/post/QUBO-NN%20---%20Reverse-Engineering-QUBO-matrices/) project. The Github can be found [here](https://github.com/instance01/qubo-nn).

(*) applied to Covid-19 by Jimenez-Guardeño et al.50
Note that a few of these references define Ising formulations and not QUBO formulations. However, these two formulations are very close to each other. As a matter of fact, converting from Ising to QUBO is as easy as setting a QUBO variable.

A QUBO Model for the Traveling Salesman Problem with Time Windows for Execution on the D-Wave 
A tutorial on Formulating and Using QUBO Models 
Derivation of QUBO formulations for sparse estimation 
QUBO Formulations for the Graph Isomorphism Problem and Related Problems
Quantum Annealing of Vehicle Routing Problem with Time, State and Capacity
A Quantum Annealing Approach for Dynamic Multi-Depot Capacitated Vehicle Routing Problem
Ising formulations of many NP problems 
Efficient Combinatorial Optimization Using Quantum Annealing
Maximum 3-SAT as QUBO
A QUBO Formulation of the k-Medoids Problem
QUBO formulation for the contact map overlap problem
A QUBO Formulation of the Stereo Matching Problem for D-Wave Quantum Annealers
Solving the Broadcast Time Problem Using a D-wave Quantum Computer
A New QUBO Objective Function for Solving the Maximum Common Subgraph Isomorphism Problem Via Quantum Annealing
Quantum Solutions for Densest K-Subgraph Problems
QUBO formulations of the longest path problem
QUBO formulations for training machine learning models
Flight Gate Assignment with a Quantum Annealer
Finding Maximum Cliques on the D-Wave Quantum Annealer
A QUBO Formulation for Eigencentrality
Multimodal Container Planning: a QUBO Formulation and Implementation on a Quantum Annealer
Characterization of QUBO reformulations for the maximum k-colorable subgraph problem
Routing and Wavelength Assignment with Protection: A Quadratic Unconstrained Binary Optimization Approach
Aircraft Loading Optimization - QUBO models under multiple constraints
Analyzing the Quantum Annealing Approach for Solving Linear Least Squares Problems
Traffic Flow Optimization Using a Quantum Annealer
Quantum Permutation Synchronization
Solving the Max-Flow Problem on a Quantum Annealing Computer
Solving the Network Shortest Path Problem on a Quantum Annealer
Quantum isomer search
A Hybrid Solution Method for the Capacitated Vehicle Routing Problem Using a Quantum Annealer
A QUBO Formulation For the K-densest Common Subgraph Isomorphism Problem Via Quantum Annealing
Detecting multiple communities using quantum annealing on the D-Wave system
Application of Quantum Annealing to Nurse Scheduling Problem
Aircraft Loading Optimization - QUBO models under multiple constraints
Adiabatic quantum algorithm for search engine ranking
Ramsey numbers and adiabatic quantum computing
Generalized Ramsey numbers through adiabatic quantum optimization
Quantum Algorithms for Mixed Binary Optimization Applied to Transaction Settlement
Solving Sensor Placement Problems In Real Water Distribution Networks Using Adiabatic Quantum Computation
A Quantum Annealing Approach for Fault Detection and Diagnosis of Graph-Based Systems
Solving the Bounded-Depth Steiner Tree Problem using an Adiabatic Quantum Computer
Adiabatic quantum graph matching with permutation matrix constraints
A QUBO Model for Gaussian Process Variance Reduction
Quantum Permutation Synchronization
Quantum computing for energy systems optimization: Challenges and opportunities
Garden optimization problems for benchmarking quantum annealers
A Study of Ising Formulations for Minimizing Setup Cost in the Two-Dimensional Cutting Stock Problem
A Novel Graph-based Approach for Determining Molecular Similarity
Drug repurposing based on a Quantum-Inspired method versus classical fingerprinting uncovers potential antivirals against SARS-CoV-[2](https://blog.xa0.de/post/List-of-QUBO-formulations/#fn:G18) including vitamin B1[2](https://blog.xa0.de/post/List-of-QUBO-formulations/#fn:G18)
Quantum Portfolio Optimization with Investment Bands and Target Volatility
Portfolio Optimisation Using the D-Wave Quantum Annealer
Advanced anneal paths for improved quantum annealing
Experiences with Scheduling Problems on Adiabatic Quantum Computers
Optimization of a refinery scheduling process with column generation and a quantum annealer
Job Shop Scheduling Solver based on Quantum Annealing
Quantum algorithms for process parallel flexible job shop scheduling
Mapping NP-hard and NP-complete optimisation problems to quadratic unconstrained binary optimisation problems.
Formulation of the Social Workers’ Problem in Quadratic Unconstrained Binary Optimization Form and Solve It on a Quantum Computer
New Hybrid Quantum Annealing Algorithms for Solving Vehicle Routing Problem
Applying the Hubbard-Stratonovich Transformation to Solve Scheduling Problems Under Inequality Constraints With Quantum Annealing
QUARK: A Framework for Quantum Computing Application Benchmarking
A case study in programming a quantum annealer for hard operational planning problems
Market Graph Clustering via QUBO and Digital Annealing
Balanced k-Means Clustering on an Adiabatic Quantum Computer
Distance-based clustering using QUBO formulations
Unconstrained binary models of the travelling salesman problem variants for quantum optimization
Optimal feature selection in credit scoring and classification using a quantum annealer
Dynamic portfolio optimization with real datasets using quantum processors and quantum-inspired tensor networks
Quantum computing approach to railway dispatching and conflict management optimization on single-track railway lines
Foundations for Workflow Application Scheduling on D-Wave System
[Solving large break minimization problems ni a mirrored double round-robin tournament using quantum annealing](https://arxiv.org/pdf/2110.07239.pdf)
[Solving the Extended Job Shop Scheduling Problem with AGVs – Classical and Quantum Approaches](https://arxiv.org/pdf/2109.04830.pdf)
[Avoiding blocking by scheduling transactions using quantum annealing](https://dl.acm.org/doi/pdf/10.1145/3410566.3410593)
[A Quantum Computational Approach to Correspondence Problems on Point Sets](https://vcai.mpi-inf.mpg.de/projects/CVPR20QA/Quantum_Approach.pdf)
[Benchmarking Quantum Annealing Against “Hard” Instances of the Bipartite Matching Problem](https://link.springer.com/article/10.1007/s42979-021-00483-1)
[Multi-car paint shop optimization with quantum annealing](https://arxiv.org/abs/2109.07876)
[Beating classical heuristics for the binary paint shop problem with the quantum approximate optimization algorithm](https://arxiv.org/abs/2011.03403)