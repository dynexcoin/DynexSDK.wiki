# Sampling Models

In the previous section we learned how to [define a model](https://github.com/dynexcoin/DynexSDK/wiki/Defining-a-Model) for the Dynex sampler.  To sample models, we need to 

1. Define the Dynex sampler object
2. Sample the model with the sampler

## Define the Dynex Sampler Object

A Dynex sampler object is created with the following command:

```
sampler = dynex.DynexSampler(model)
```

which returns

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
