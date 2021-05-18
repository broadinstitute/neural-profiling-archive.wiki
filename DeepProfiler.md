# DeepProfiler
DeepProfiler is a core part of this project since it gives me the framework to run and train networks on the cell images.

DeepProfiler repo: https://github.com/cytomining/DeepProfiler

Juan's repo for experimental data and results with DP. Part of the repo includes some metrics that are important (and may need to be added to cyto-eval) https://github.com/broadinstitute/DeepProfilerExperiments/tree/master/ta-orf

## Installation
First, check out the [installation guide](https://github.com/cytomining/DeepProfiler/wiki/1.-Installing-DeepProfiler) on DeepProfiler. 
Here is my guide to the installation :) 

1. Do not use conda. Install and use virtual env and pip instead. 
2. Make sure your pip is up to date.
3. I am not 100% sure, but python 3.6 seems to be the safer option than 3.8.X since you will be running an old tensorflow (TF)
4. git clone the DeepProfiler (DP) repo and then `pip install -e`
5. Manually add 


## Speeds 
Here I log the speeds at which the models run on different instances.
Check the instances for their details: https://aws.amazon.com/ec2/instance-types/

I have decided to give the speeds in terms of seconds that a well needs. Example: 2 seconds per site:
1 Well = 9 sites ~ 20 seconds
1 PLate = 386 wells ~ 7700 seconds ~ 2.15 hours
Lincs dataset = 136 plates ~ 290 hours ~ 12 days
Lincs dataset with only DMSO & 1 concentration ~ 53 hours

### P2
P2 instances are intended for general-purpose GPU compute applications.
High-performance NVIDIA K80 GPUs, each with 2,496 parallel processing cores and 12GiB of GPU memory

CPU on P2 (4 cores) 
~ 200 seconds per Site

GPU P2 Tesla K80 
~ 10 seconds per site

### P3 
This is the next generation after P2s
P3 runs a NVIDIA Tesla V100
~ 2.2 seconds per site

### Next higher generation