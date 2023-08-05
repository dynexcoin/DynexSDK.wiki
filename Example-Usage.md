Find a solution to a QUBO problem:

```
import dynex
import dimod

# Define the QUBU problem:
bqmodel = dimod.BinaryQuadraticModel({0: -1, 1: -1}, {(0, 1): 2}, 0.0, dimod.BINARY)  

# Sample the problem:
model = dynex.BQM(bqmodel)
sampler = dynex.DynexSampler(model)
sampleset = sampler.sample(num_reads=32, annealing_time = 100)

# Output the result:
print(sampleset)
```

Output during sampling:

![output](https://github.com/dynexcoin/DynexSDK/blob/main/img/output1.png)

Result:

![output](https://github.com/dynexcoin/DynexSDK/blob/main/img/output2.png)