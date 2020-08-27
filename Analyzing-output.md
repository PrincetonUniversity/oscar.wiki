The wrapper function `run_model` returns a dictionary of `DataSets` containing the parameters specified for the model run, the initial conditions taken for the historical and scenario simulations, the forcing data for each, and the model output (simulated quantities) for each. Starting with the example of the RCP scenario simulations given in the [Quickstart](Home#quickstart), we see that `model_output` contains the keys `Par`, `Ini_hist`, `For_hist`, `Out_hist`, `Ini_scen`, `For_scen`, and `Out_scen`.

Typically, we are just interested in comparing the forcing data with the output data. The historical data ends in the crossover year (taken to be 2014 in this course), which is where the scenario data starts. To combine the historical and scenario data, which will make it easier to plot timeseries of quantities throughout the entire simulation, we can concatenate the `DataSets` along the `year` dimension:
```python
For = xr.concat([model_output['For_hist'],model_output['For_scen']],dim='year')
Out = xr.concat([model_output['Out_hist'],model_output['Out_scen']],dim='year')
```

Now, we can easily plot, for example, the methane emissions in the RCP4.5 scenario. To do this, we will use the `year` dimension of the forcing dataset as the *x* variable, and `.sum()` the CH4 emissions over all the regions of the globe, and `.sel()` just the RCP4.5 scenario.

```python
fig,ax = plt.subplots()
ax.plot(For['year'],For['E_CH4'].sum('reg_land').sel(scen='RCP4.5'))
ax.set_xlabel('year')
ax.set_ylabel('E_CH4 [TgC/yr]')
```

[[https://github.com/PrincetonUniversity/OSCAR/blob/master/figures/E_CH4.PNG]]