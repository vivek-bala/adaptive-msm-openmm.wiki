# MSM report - July 10

# Objective

The designed experiment aims to run the adaptive MSM algorithm for various data points by varying three
parameters - duration of the simulation (X ns), ensemble size (N) and total number of iteration (K). We observe the fractional population of the microstates and the macrostates at the end of all iterations for similarities or patterns. The objective of the experiment is to validate our implementation of the MSM algorithm with EnTK.

## Experiment Setup

### Exp A: Vary ensemble size and duration 

In this experiment set, we vary the ensemble size [1,10,100] and the duration of each simulation [200,20,2] (ns) and keep the total number of iterations constant at 1. The aggregate simulated time is kept constant at 200ns.

**Macrostate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-200-ensemble-1-iters-1/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-20-ensemble-10-iters-1/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-2-ensemble-100-iters-1/macrostate-frac-pop.png)

**Microstate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-200-ensemble-1-iters-1/microstate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-20-ensemble-10-iters-1/microstate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-2-ensemble-100-iters-1/microstate-frac-pop.png)

![Legend](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-2-ensemble-100-iters-1/microstate-legend.png)


### Exp B: Vary ensemble size and iterations

In this experiment set, we vary the ensemble size [1,10,100] and the iterations [200,20,2] and keep the duration of each simulation constant at 1 ns. The aggregate simulated time is kept constant at 200ns.

**Macrostate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-1-ensemble-1-iters-200/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-1-ensemble-10-iters-20/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-1-ensemble-100-iters-2/macrostate-frac-pop.png)


**Microstate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-1-ensemble-1-iters-200/microstate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-1-ensemble-10-iters-20/microstate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-1-ensemble-100-iters-2/microstate-frac-pop.png)

![Legend](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/dur-1-ensemble-100-iters-2/microstate-legend.png)