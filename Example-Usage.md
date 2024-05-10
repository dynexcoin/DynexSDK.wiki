Find a solution to a QUBO problem:

```
import dynex
import dimod

# Define the QUBU problem:
bqmodel = dimod.BinaryQuadraticModel({0: -1, 1: -1}, {(0, 1): 2}, 0.0, dimod.BINARY)  

# Sample the problem:
model = dynex.BQM(bqmodel)
sampler = dynex.DynexSampler(model, mainnet=False) # using local testnet sampler
sampleset = sampler.sample(num_reads=32, annealing_time = 100)

# Output the result:
print(sampleset)
```

Output during sampling:

```
[DYNEX] SAMPLER INITIALISED
[DYNEX|TESTNET] *** WAITING FOR READS ***
╭────────────┬─────────────┬───────────┬───────────────────────────┬─────────┬─────────┬────────────────╮
│   DYNEXJOB │   BLOCK FEE │ ELAPSED   │ WORKERS READ              │ CHIPS   │ STEPS   │ GROUND STATE   │
├────────────┼─────────────┼───────────┼───────────────────────────┼─────────┼─────────┼────────────────┤
│         -1 │           0 │           │ *** WAITING FOR READS *** │         │         │                │
╰────────────┴─────────────┴───────────┴───────────────────────────┴─────────┴─────────┴────────────────╯

[DYNEX] FINISHED READ AFTER 0.01 SECONDS
[DYNEX] SAMPLESET READY
   0  1 energy num_oc.
0  1  0   -1.0       1
['BINARY', 1 rows, 1 samples, 2 variables]```


Result:

   0  1 energy num_oc.
0  0  1   -1.0       1
['BINARY', 1 rows, 1 samples, 2 variables]
``` 

Learn more:
- [Advanced examples](https://github.com/dynexcoin/DynexSDK/wiki/Advanced-Examples)