The Dynex sampler needs a "model" object for sampling. Based on the problem formulation, multiple model classes are supported.

## SAT Models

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