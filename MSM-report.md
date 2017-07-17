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

In this experiment set, we vary the ensemble size [1,10,100] and the duration of each simulation [100,10,1] (ns) and keep the total number of iterations constant at 1. The aggregate simulated time is kept constant at 200ns.

**Macrostate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-100-ensemble-1-iters-1/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-10-ensemble-10-iters-1/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-1-ensemble-100-iters-1/macrostate-frac-pop.png)

**Microstate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-100-ensemble-1-iters-1/microstate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-10-ensemble-10-iters-1/microstate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-1-ensemble-100-iters-1/microstate-frac-pop.png)

![Legend](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/dur-1-ensemble-100-iters-1/microstate-legend.png)


### Exp B: Vary ensemble size and iterations

In this experiment set, we vary the ensemble size [1,10,100] and the iterations [100,10,1] and keep the duration of each simulation constant at 1 ns. The aggregate simulated time is kept constant at 200ns.

**Macrostate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-1-ensemble-1-iters-100/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-1-ensemble-10-iters-10/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-1-ensemble-100-iters-1/macrostate-frac-pop.png)


**Microstate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-1-ensemble-1-iters-100/microstate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-1-ensemble-10-iters-10/microstate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-1-ensemble-100-iters-1/microstate-frac-pop.png)

![Legend](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100/dur-1-ensemble-100-iters-1/microstate-legend.png)


## Inference/Comments

The various microstates and macrostates seem to end up with different fractional populations with different parameter combinations. Thus showing that the results are sensitive to the configuration of the experiment.

TODO: Will also add the fractional population from the reference data; if some consistency or validation can be observed from the results then I will add exp C: varying duration of simulation with number of iterations.

The reference data is added as the first set of plots in this document. The results that are closest to the reference data are from exp B with the configurations(duration in ns, ensemble size, iterations): (1,1,100) and (1,10,10).