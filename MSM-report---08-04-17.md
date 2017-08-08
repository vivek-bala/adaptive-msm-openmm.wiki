# MSM report

* Adaptive MSM implementation using EnTK with gromacs as the simulation kernel and msmbuilder (from copernicus repo). Multiple methods for plotting were discussed:
    * Track 0: 
        * Plot the trajectories generated (in the simulation phase) in phi-psi space. The phi-psi space is discretized into multiple bins. Depending on the (phi, psi) value of the trajectories, the respective bin's count is incremented.
        * Check if the values occupy only two quadrants in phi-psi space.
        * If they don't, there might be a mistake in the clustering phase. Change Kmeans to Kcenters clustering.
        * Plot: ![](https://github.com/radical-experiments/adaptive-entk-data-plots/blob/master/adaptive-msm/new_tracks/data_02_27_2017/track0/plots/phi_psi_input_scatter_iter8.png)
        * Script: https://github.com/radical-experiments/adaptive-entk-data-plots/blob/master/adaptive-msm/new_tracks/data_02_27_2017/track0/plot_psi_psi_input.ipynb


    * Track 1:
        * Let Si be the stationary probability of the ith macrostate. Each microstate mj assigned to this macrostate has the stationary probability: Si / Total number of microstates within this macrostate.
        * Hence, each macrostate has an associated (phi,psi) value from its configuration and stationary probability.
        * Use the probability to determine the free energy associated with that microstate, plot it in phi-psi space.
        * Plot: ![](https://github.com/radical-experiments/adaptive-entk-data-plots/blob/master/adaptive-msm/new_tracks/data_02_27_2017/track1/plots/free_energy_iter8.png)
        * Script: https://github.com/radical-experiments/adaptive-entk-data-plots/blob/master/adaptive-msm/new_tracks/data_02_27_2017/track1/plot_pmf_adap_msm.ipynb
        


    * Track 2:
        * Randomly sample Nx configurations from each macrostate.
        * Each of these configurations will have a (phi, psi) value.
        * Discretize the psi, phi space into multiple bins. Iterate through all the (psi,phi) values from the configurations and increment the respective bin's count.
        * Plot: ![](https://github.com/radical-experiments/adaptive-entk-data-plots/blob/master/adaptive-msm/new_tracks/data_02_27_2017/track2/plots/free_energy_hist_iter8.png)
        * Script: https://github.com/radical-experiments/adaptive-entk-data-plots/blob/master/adaptive-msm/new_tracks/data_02_27_2017/track2/plot_pmf_adap_msm.ipynb

* I also made attempts with different versions of msmbuilder and pyemma to generate psi-phi plots with the above data. Unfortunately, couldn't go too far ahead. For example, the latest version of msmbuilder documentation (and to an extent api) let's you plot along tica coordinates. I was not able to find the methods to generate plots/data along psi-phi values.

* Investigation of fractional population and uncertainty in eigen values

    * Reference data: https://figshare.com/articles/new_fileset/1026131
    * MSMBuilder version: 3.8
    * Results: https://github.com/vivek-bala/adaptive-msm-openmm/wiki/MSM-report-(new-config)
    * Scripts and raw data: https://github.com/vivek-bala/adaptive-msm-openmm/tree/master/entk2/ala/exp_data
