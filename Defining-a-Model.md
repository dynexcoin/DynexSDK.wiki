The Dynex sampler needs a "model" object for sampling. Based on the problem formulation, multiple model classes are supported.

## Binary Quadratic Model (BQM)

Dimod's [dimod.binary.BinaryQuadraticModel](https://docs.ocean.dwavesys.com/en/stable/docs_dimod/reference/models.html#dimod.binary.BinaryQuadraticModel) (BQM) contains linear and quadratic biases for problems formulated as binary quadratic models as well as additional information such as variable labels and offset.

Given a binary quadratic model bqm:

```
bqm = dimod.BinaryQuadraticModel({'x1': 1.0, 'x2': -1.5, 'x3': 2.0}, 
                                 {('x1', 'x2'): 1.0, ('x2', 'x3'): -2.0}, 
                                 0.0, dimod.BINARY)
```

The model can be defined with:

```
model = dynex.BQM(bqm)
```

Returns:

```
[DYNEX] MODEL CONVERTED TO QUBO
[DYNEX] PRECISION SET TO 0.0001
[DYNEX] QUBO: Constant offset of the binary quadratic model: 0.0
```

This shows us that the model has been successfully assigned and converted to QUBO, which is the default input definition for the Ising/QUBO samplers running on the Dynex Platform. We also get information about the precision of the model (if the precision is not fitting in fp64, it is recommended to increase / change the factors of the model) and the constant offset (Constant energy offset associated with the model) of our [binary quadratic model](https://docs.ocean.dwavesys.com/en/stable/docs_dimod/reference/models.html#bqm-class), all of which is determined automatically by the class.

## Constraint Quadratic Model (CQM)

Dimod's [dimod.ConstrainedQuadraticModel](https://docs.ocean.dwavesys.com/en/stable/docs_dimod/reference/models.html#dimod.ConstrainedQuadraticModel) (CQM) contains linear and quadratic biases for problems formulated as constrained quadratic models as well as additional information such as variable labels, offsets, and equality and inequality constraints.

Given a constraint quadratic model cqm:

```
num_widget_a = dimod.Integer('num_widget_a', upper_bound=7)
num_widget_b = dimod.Integer('num_widget_b', upper_bound=3)
cqm = dimod.ConstrainedQuadraticModel()
cqm.set_objective(-3 * num_widget_a - 4 * num_widget_b)
cqm.add_constraint(num_widget_a + num_widget_b <= 5, label='total widgets')
```

The model can be defined with:

```
model = dynex.CQM(cqm)
```

Returns:

```
[DYNEX] MODEL CONVERTED TO QUBO
[DYNEX] PRECISION SET TO 0.1
[DYNEX] QUBO: Constant offset of the binary quadratic model: 3000.0
```

This shows us that the model has been successfully assigned and converted to QUBO, which is the default input definition for the Ising/QUBO samplers running on the Dynex Platform. We also get information about the precision of the model (if the precision is not fitting in fp64, it is recommended to increase / change the factors of the model) and the constant offset (Constant energy offset associated with the model) of our [binary quadratic model](https://docs.ocean.dwavesys.com/en/stable/docs_dimod/reference/models.html#bqm-class), all of which is determined automatically by the class.

## Discrete Quadratic Model (DQM)

The [discrete quadratic model](https://docs.ocean.dwavesys.com/en/latest/concepts/dqm.html) (DQM) is a polynomial over discrete variables, with all terms of degree two or less, where a discrete variable represents some collection of distinct values, such as {red, green, blue, yellow} or {3.2, 67}, which are called the variable’s cases.

Example:

```
cases = ["rock", "paper", "scissors"]
win = {"rock": "scissors", "paper": "rock", "scissors": "paper"}
dqm = dimod.DiscreteQuadraticModel()
dqm.add_variable(3, label='my_hand')
dqm.add_variable(3, label='their_hand')

for my_idx, my_case in enumerate(cases):
    for their_idx, their_case in enumerate(cases):
       if win[my_case] == their_case:
          dqm.set_quadratic('my_hand', 'their_hand',
                            {(my_idx, their_idx): -1})
       if win[their_case] == my_case:
          dqm.set_quadratic('my_hand', 'their_hand',
                            {(my_idx, their_idx): 1})

model = dynex.DQM(dqm)
sampler = dynex.DynexSampler(model, mainnet=False);
sampleset = sampler.sample(num_reads=1000, annealing_time = 10);
print(sampleset)
print("{} beats {}".format(cases[sampleset.first.sample['my_hand']],
                            cases[sampleset.first.sample['their_hand']]))  
```

Returns:

```
[DYNEX] SAMPLER INITIALISED
[DYNEX|TESTNET] *** WAITING FOR READS ***
╭────────────┬──────────┬─────────────────┬─────────────┬───────────┬───────────────────────────┬────────────┬─────────┬────────────────╮
│   DYNEXJOB │   QUBITS │   QUANTUM GATES │   BLOCK FEE │ ELAPSED   │ WORKERS READ              │ CIRCUITS   │ STEPS   │ GROUND STATE   │
├────────────┼──────────┼─────────────────┼─────────────┼───────────┼───────────────────────────┼────────────┼─────────┼────────────────┤
│         -1 │       14 │              32 │           0 │           │ *** WAITING FOR READS *** │            │         │                │
╰────────────┴──────────┴─────────────────┴─────────────┴───────────┴───────────────────────────┴────────────┴─────────┴────────────────╯

[DYNEX] FINISHED READ AFTER 0.79 SECONDS
[DYNEX] SAMPLESET READY
  my_hand their_hand energy num_oc.
0       2          1      0       1
['INTEGER', 1 rows, 1 samples, 2 variables]
scissors beats paper
```

## Quadratic Unconstrained Binary Optimization (QUBO) Model

Quadratic unconstrained binary optimization (QUBO), also known as unconstrained binary quadratic programming (UBQP), is a combinatorial optimization problem with a wide range of applications from finance and economics to machine learning.

Given a generic QUBO model Q:

```
Q = {(0, 0): -1, (1, 1): -1, (0, 1): 2}
```

The model can be defined with:

```
bqm = dimod.BinaryQuadraticModel.from_qubo(Q, offset = 0.0)
model = dynex.BQM(bqm)
```

Returns:

```
[DYNEX] MODEL CONVERTED TO QUBO
[DYNEX] PRECISION SET TO 0.0001
[DYNEX] QUBO: Constant offset of the binary quadratic model: 0.0
```

This shows us that the model has been successfully assigned and converted to QUBO, which is the default input definition for the Ising/QUBO samplers running on the Dynex Platform. We also get information about the precision of the model (if the precision is not fitting in fp64, it is recommended to increase / change the factors of the model) and the constant offset (Constant energy offset associated with the model) of our [binary quadratic model](https://docs.ocean.dwavesys.com/en/stable/docs_dimod/reference/models.html#bqm-class), all of which is determined automatically by the class.

## SAT Model

Given clauses of a SAT problem:

```
clauses = [[1, -2, 3], [-1, 4, 5], [6, 7, -8], [-9, -10, 11], [12, 13, -14],
           [-1, 15, -16], [17, -18, 19], [-20, 2, 3], [4, -5, 6], [-7, 8, 9],
           [10, 11, -12], [-13, -14, 15], [16, 17, -18], [-19, 20, 1], [2, -3, 4],
           [-5, 6, 7], [8, 9, -10], [-11, -12, 13], [14, 15, -16], [-17, 18, 19]]
```

The model can be defined with:

```
model =  dynex.SAT(clauses)
```

For SAT models, no output is being generated as the Dynex Platform supports SAT and MAXSAT problems natively.