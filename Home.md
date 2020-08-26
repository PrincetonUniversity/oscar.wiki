Documentation for the version of the compact Earth system model `OSCAR` modified for the Princeton University course ENV367 "Earth System Modelling, assessing mitigation strategies" taught by Laure Resplandy. 

This repository is a fork of [https://github.com/tgasser/OSCAR](https://github.com/tgasser/OSCAR), with modifications made to facilitate the ENV367 course. The contents of this Wiki are largely copied from the supporting documemtation [https://github.com/tgasser/OSCAR/blob/master/MANUAL.md](https://github.com/tgasser/OSCAR/blob/master/MANUAL.md) and examples in the [https://github.com/tgasser/OSCAR/blob/master/](OSCAR repository) , as well as documentation specific to the ENV367 course.

We have created an `env-geo-367` conda environment and an `oscar` package dedicated to the course which are installed on the Princeton University server Adroit. This environment and package are designed to facilitate the use of the model. For instance, you should be able to easily load the model by running `import oscar` from a Jupyter notebook you are running on Adroit using this `env-geo-367` environment.

NOTE: this material is a work in progress. If you find some mistakes or have suggestions, please let us know.

## Core structure of the code

Here is a quick overview of the files contained in the `oscar` package and their content.

| File | Content |
| --- | --- |
| `cls_main` | definition of the `Model` and `Process` classes upon which the model OSCAR v3 is based |
| `fct_calib` | functions to calibrate some of the model's parameters |
| `fct_genD` | functions to generate consistent timeseries of drivers |
| `fct_genMC` | functions to generate the Monte Carlo setup |
| `fct_loadD` | functions to load the primary drivers |
| `fct_loadP` | functions to load the primary parameters, some of them being loaded from files and others manually written there |
| `fct_misc` | a bunch of useful functions, notably including the solving schemes, a generic loading function called `load_data`, and a function to regionally aggregate datasets called `aggreg_region` |
| `fct_process` | equations for the physical processes constituting OSCAR; also contains `OSCAR` and submodels |
| `fct_wrap` | wrapper function to easily run the model in standard mode |


## Quickstart

To run the `OSCAR` model, one must:
1. import the `OSCAR` function and possibly some other functions (e.g. wrapper to run model and load the forcing data)
2. define the `Ini` (initial state), `For` (forcing data) and `Par` (parameters) arguments; 
3. call `OSCAR` with these arguments (and possibly other optional arguments). 

`OSCAR` is most easily run by using the `run_model` wrapper function (imported from `oscar.fct_wrap`). This function will run two sets of simulations: first, a *historical* simulation using historical observation-based emissions, radiative forcing, and land use and land coverage changes between 1750 and 2014. Then, it will run *scenario* simulations of possible future paths after 2014. The properties of the future scenario are supplied by the user as a forcing data in the `For1` argument and should include future emissions, radiative forcing, land use and land coverage changes. Examples of future forcing data are the Representative Concentration Pathways (RCPs) and Shared Socioeconomic Pathways (SSPs) widely used by the scientific community and in the reports from the International Panel on Climate Change (IPCC). 

Forcing data corresponding to the RCPs and SSPs are provided in `OSCAR` and can be created using the `load_all_scen` function (imported from `oscar.fct_loadD`).

A basic example of such usage, taken from the OSCAR documentation Example 1, is given below. It first performs a historical simulation from 1750 to 2014, with the industrial era starting in 1750. Then, it performs a "future scenario" simulation, with emissions prescribed by the four RCP scenarios, between 2014 and 2100.

```python
## 1. Import functions: OSCAR, the run_model wrapper to run historical and future scenario and the load_all_scen function to generate future forcing dataset.
from oscar.fct_wrap import run_model
from oscar.fct_process import OSCAR
from oscar.fct_loadD import load_all_scen

## use the `load_all_scen` function to generate the forcings of the future scenarios (here the RCPs)
For_rcp = load_all_scen(group_scen=['RCP2.6', 'RCP4.5', 'RCP6.0', 'RCP8.5'], LCC='gross', mod_region='RCP_5reg')

## The following line allows to keep all the variables that are solved for in the simulation (not done by default)
var_keep = list(OSCAR._processes.keys())

## run the model and save output
model_output = run_model(OSCAR, (1750, 1750, 2014, 2100), For1=For_rcp, mod_region='RCP_5reg', output=True, var_keep=var_keep,)
```

Notes: 
The `mod_region` parameter specifies the method by which parts of the globe are partitioned into regions when defining emissions and regional properties. An explanation of the regions is given on the [Regions](Description-of-regions) page.

The `LCC` parameter 