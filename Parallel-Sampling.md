In the precious sections we learned how to [define models](https://github.com/dynexcoin/DynexSDK/wiki/Defining-a-Model) and how to [perform sampling](https://github.com/dynexcoin/DynexSDK/wiki/Sampling-Models). Because samplings are performed decentralised on the Dynex Platform, it is also possible to sample models in parallel. This section explains how to sample multiple models in parallel on the Dynex Platform. Please note that parallel sampling is only possible on the Dynex mainnet (by setting the sampling parameter to 'mainnet=True', which is the default value), local sampling does not support parallel sampling.

# Parallel Sampling on the Dynex Platform

The Dynex sampler class is thread-safe and can therefore be parallelised. This is for example especially useful for federated learning tasks where multiple models / network layers have to be computed at the same time. Here we show an example where we run 8 samplers in parallel, collect the results and print them.

To facilitate parallel sampling, we use Python's multiprocessing libary:

```
import multiprocessing
```

Then we define a parallel sampler function:

```
def parallelsampler(q,x, model):
    print('Sampler:' + str(x) + ' started');
    sampler = dynex.DynexSampler(model,  mainnet=True, logging=False, description='SDK Parallel Job');
    sampleset = sampler.sample(num_reads=10000, annealing_time = 1000, debugging=False);
    print('Sampler:' + str(x) + ' finished');
    q.put(sampler.dimod_assignments);
    return
```

Next we start eight parallel jobs as an example, collect the results and print the assignments:

```
model = dynex.BQM(bqm) 
PARALLEL_INSTANCES = 8 

jobs = [];
results = [];

# Define n samplers:
for i in range(PARALLEL_INSTANCES):
    q = Queue()
    results.append(q)
    p = multiprocessing.Process(target=parallelsampler, args=(q,i,model,))
    jobs.append(p)
    p.start()

# wait for samplers to finish:
for job in jobs:
    job.join()

# collect samples for each job:
for result in results:
    assignments = result.get();
    print(assignments);
```

Note that this example samples the same model on all 8 parallel samplers for demonstration purposes. Usually one would use different models for each job.