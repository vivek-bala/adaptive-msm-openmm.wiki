# MSM report 

# Objective

The designed experiment aims to run the adaptive MSM algorithm for various data points by varying three
parameters - duration of the simulation (X ns), ensemble size (N) and total number of iteration (K). We observe the fractional population of the microstates and the macrostates at the end of all iterations for similarities or patterns. The objective of the experiment is to validate our implementation of the MSM algorithm with EnTK.

## Reference Data

**Macrostate fractional population**


![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/ref_data/macrostate-frac-pop.png)

**Microstate fractional population**


![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/ref_data/microstate-frac-pop.png)

## Experiment Setup

### Exp A: Vary ensemble size and duration 

In this experiment set, we vary the ensemble size [1,10,100] and the duration of each simulation [200,20,2] (ns) and keep the total number of iterations constant at 1. The aggregate simulated time is kept constant at 200ns.

**Macrostate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-200-ensemble-1-iters-1/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-20-ensemble-10-iters-1/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-2-ensemble-100-iters-1/macrostate-frac-pop.png)

**Microstate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-200-ensemble-1-iters-1/microstate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-20-ensemble-10-iters-1/microstate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-2-ensemble-100-iters-1/microstate-frac-pop.png)

![Legend](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-2-ensemble-100-iters-1/microstate-legend.png)


### Exp B: Vary ensemble size and iterations

In this experiment set, we vary the ensemble size [1,10,100] and the iterations [200,20,2] and keep the duration of each simulation constant at 1 ns. The aggregate simulated time is kept constant at 200ns.

**Macrostate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-1-ensemble-1-iters-200/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-1-ensemble-10-iters-20/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-1-ensemble-100-iters-2/macrostate-frac-pop.png)


**Microstate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-1-ensemble-1-iters-200/microstate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-1-ensemble-10-iters-20/microstate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-1-ensemble-100-iters-2/microstate-frac-pop.png)

![Legend](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-1-ensemble-100-iters-2/microstate-legend.png)


## Inference/Comments

The various microstates and macrostates seem to end up with different fractional populations with different parameter combinations. I will verify that the state labels are indeed consistent across the results (I will use the cluster centers to verify the assignment of the state label). Even if we go ahead with the assumption that state label assignments, it is hard to look for consistency in the results. That might possibly not be unexpected from the science point of view. 

TODO: Will also add the fractional population from the reference data; if some consistency or validation can be observed from the results then I will add exp C: varying duration of simulation with number of iterations.