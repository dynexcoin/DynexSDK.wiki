# Sampling Models

In the previous section we learned how to [define a model](https://github.com/dynexcoin/DynexSDK/wiki/Defining-a-Model) for the Dynex sampler.  To sample models, we need to 

1. [Define the Dynex sampler object](https://github.com/dynexcoin/DynexSDK/wiki/Sampling-Models#defining-the-dynex-sampler-object)
2. [Sample the model with the sampler](https://github.com/dynexcoin/DynexSDK/wiki/Sampling-Models#sampling-with-the-sampler)

## Defining the Dynex Sampler Object

A Dynex sampler object is created with the following command:

```
sampler = dynex.DynexSampler(model)
```

which returns a sampler object and outputs

```
[DYNEX] SAMPLER INITIALISED
```

indicating the the sampler object has been successfully initialised. The following (optional) parameters can be set:

### logging (Default: True)

Defines if the sampler class should show logging information during initialisation and the sampling process.

```
sampler = dynex.DynexSampler(model, logging=False);
```

Silences logging information.

### mainnet (Default: True)

Defines if you want to use the Dynex Platform for sampling or the local sampler. Especially during implementation and testing it is advisable to work with a local sampler before having large scale samples run on the Dynex Platform. Usage of the local sampler requires minimum one GPU on your local machine.

```
sampler = dynex.DynexSampler(model, mainnet=False)
```

Defines that the sampler will use the local GPU for sampling.

### description (Default: 'Dynex SDK Job')

You can define an individual descriptor label which is also being shown on the Dynex job boards. 

```
sampler = dynex.DynexSampler(model, description='Dynex SDK test')
``` 

Will show sampled jobs on the Dynex job boards as "Dynex SDK test".

## Sampling with the Sampler

With the sampler object being defined, we can start the sampling process. Depending on the configuration of your sampler, the sampling can be performed locally on the local GPU or on the Dynex Platform.

### Local Sampling

The following example creates a simple problem and samples it locally using the local GPU:

```
import dynex
import dimod
from pyqubo import Array

# Define the QUBO problem:
N = 15
K = 3
numbers = [4.8097315016016315, 4.325157567810298, 2.9877429101815127,
           3.199880179616316, 0.5787939511978596, 1.2520928214246918,
           2.262867466401502, 1.2300003067401255, 2.1601079352817925,
           3.63753899583021, 4.598232793833491, 2.6215815162575646,
           3.4227134835783364, 0.28254151584552023, 4.2548151473817075]

q = Array.create('q', N, 'BINARY')
H = sum(numbers[i] * q[i] for i in range(N)) + 5.0 * (sum(q) - K)**2
model = H.compile()
Q, offset = model.to_qubo(index_label=True)

# BQM from QUBO:
bqm = dimod.BinaryQuadraticModel.from_qubo(Q, offset)

# sample on Dynex:
model = dynex.BQM(bqm);
sampler = dynex.DynexSampler(model,  mainnet=False);
sampleset = sampler.sample(num_reads=10000, annealing_time = 1000, debugging=False);
print('Result:',sampler.dimod_assignments)
```

