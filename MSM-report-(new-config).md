# MSM report (config 2)

# Objective

The designed experiment aims to run the adaptive MSM algorithm for various data points by varying three
parameters - duration of the simulation (X ns), ensemble size (N) and total number of iteration (K). We observe the fractional population of the microstates and the macrostates at the end of all iterations for similarities or patterns. The objective of the experiment is to validate our implementation of the MSM algorithm with EnTK.

## Reference Data

**Macrostate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/ref_data/macrostate-frac-pop.png)

**Uncertainty in eigen values**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/ref_data/uncertainty-macro.png)


## Experiment Setup

### Exp A: Vary ensemble size and duration 

In this experiment set, we vary the ensemble size [1,10,100] and the duration of each simulation [100,10,1] (ns) and keep the total number of iterations constant at 1. The aggregate simulated time is kept constant at 100ns.

**Macrostate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100_config_2/dur-100-ensemble-1-iters-1/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100_config_2/dur-10-ensemble-10-iters-1/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100_config_2/dur-1-ensemble-100-iters-1/macrostate-frac-pop.png)

**Uncertainty in eigen values**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100_with_ue/dur-100-ensemble-1-iters-1/uncertainty-macro.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100_with_ue/dur-10-ensemble-10-iters-1/uncertainty-macro.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100_with_ue/dur-1-ensemble-100-iters-1/uncertainty-macro.png)


### Exp B: Vary ensemble size and iterations

In this experiment set, we vary the ensemble size [1,10,100] and the iterations [100,10,1] and keep the duration of each simulation constant at 1 ns. The aggregate simulated time is kept constant at 100ns.

**Macrostate fractional population**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100_config_2/dur-1-ensemble-1-iters-100/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100_config_2/dur-1-ensemble-10-iters-10/macrostate-frac-pop.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100_config_2/dur-1-ensemble-100-iters-1/macrostate-frac-pop.png)

**Uncertainty in eigen values**

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100_with_ue/dur-1-ensemble-1-iters-100/uncertainty-macro.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100_with_ue/dur-1-ensemble-10-iters-10/uncertainty-macro.png)

![](https://github.com/vivek-bala/adaptive-msm-openmm/blob/master/entk2/ala/exp_data/data_100_with_ue/dur-1-ensemble-100-iters-1/uncertainty-macro.png)


## Inference/Comments

We again see that the various macrostates seem to end up with different fractional populations with different parameter combinations. Thus showing that the results are sensitive to the configuration of the experiment.

**Note**: I have also presented the uncertainty in the eigen values of the macrostate transition matrix between the reference data and the experiment data. As can be seen in the corresponding plots in exp A, the relative order seems to be consistent between the two data and may be considered for validation purposes. In the uncertainty plots in exp B, you can see how the uncertainty reduces and tends to a steady state as a consequence of more iterations. This may be used for a weak validation of implementation of the algorithm (possibly with more iterations to add more data points showing strongly the steady state behaviour).

Link to paper: https://www.nature.com/articles/srep31232. The paper discusses RMSD which I am not sure how to find as there is I can't find a function to produce that in msmbuilder. The other data discussed in the paper is free energy plots which we have visited before.

The reference data is added as the first set of plots in this document. The results that are closest to the reference data are from exp B with the configurations(duration in ns, ensemble size, iterations): (1,1,100) and (1,10,10).
