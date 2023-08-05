The Dynex sampler needs a "model" object for sampling. Based on the problem formulation, multiple model classes are supported.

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

## Binary Quadratic Model

Given a binary quadratic model bqm:

```
bqm = dimod.BinaryQuadraticModel({'x1': 1.0, 'x2': -1.5, 'x3': 2.0}, 
                                     {('x1', 'x2'): 1.0, ('x2', 'x3'): -2.0}, 
                                      0.0, dimod.BINARY)
```

The model can be defined with:

```
model = dynex.BQM(bqm);
```

## Constraint Quadratic Model

Given a constraint quadratic model bqm:

```
num_widget_a = dimod.Integer('num_widget_a', upper_bound=7)
num_widget_b = dimod.Integer('num_widget_b', upper_bound=3)
cqm = dimod.ConstrainedQuadraticModel()
cqm.set_objective(-3 * num_widget_a - 4 * num_widget_b)
cqm.add_constraint(num_widget_a + num_widget_b <= 5, label='total widgets')
'total widgets'
```

The model can be defined with:

```
model = dynex.CQM(cqm);
```