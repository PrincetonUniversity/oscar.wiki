Custom scenarios can be run using the `run_model` wrapper by changing the forcing `DataSet` supplied to the `For1` parameter. The following table gives the various drivers that the model considers. The drivers are compromised of those defining emissions (those starting with `E`), those defining changes in land use and land coverage (those starting with `d`), and those related to the radiative forcing (those starting with `RF`).

| In code | In papers | Units | Dims |
| --- | --- | --- | --- |
| `Eff` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{FF}" /> | PgC yr<sup>-1</sup> | `year, reg_land` |
| `E_CH4` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{CH_4}" /> | TgC yr<sup>-1</sup> | `year, reg_land` |
| `E_N2O` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{N_2O}" /> | TgN yr<sup>-1</sup> | `year, reg_land` |
| `E_Xhalo` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{X}" /> | Gg yr<sup>-1</sup> | `year, reg_land, spc_halo` |
| `E_NOX` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{NO_x}" /> | TgN yr<sup>-1</sup> | `year, reg_land` |
| `E_CO` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{CO}" /> | TgC yr<sup>-1</sup> | `year, reg_land` |
| `E_VOC` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{VOC}" /> | Tg yr<sup>-1</sup> | `year, reg_land` |
| `E_SO2` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{SO_2}" /> | TgS yr<sup>-1</sup> | `year, reg_land` |
| `E_NH3` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{NH_3}" /> | TgN yr<sup>-1</sup> | `year, reg_land` |
| `E_OC` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{OC}" /> | TgC yr<sup>-1</sup> | `year, reg_land` |
| `E_BC` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{BC}" /> | TgC yr<sup>-1</sup> | `year, reg_land` |
||||
| `d_Acover` | <img src="https://latex.codecogs.com/gif.latex?\delta\!\,A" /> | Mha yr<sup>-1</sup> | `year, reg_land, bio_from, bio_to` |
| `d_Hwood` | <img src="https://latex.codecogs.com/gif.latex?\delta\!\,H" /> | PgC yr<sup>-1</sup> | `year, reg_land, bio_land` |
| `d_Ashift` | <img src="https://latex.codecogs.com/gif.latex?\delta\!\,S" /> | Mha yr<sup>-1</sup> | `year, reg_land, bio_from, bio_to` |
||||
| `RF_contr` | <img src="https://latex.codecogs.com/gif.latex?\mathrm{RF}_\mathrm{con}" /> | W m<sup>-2</sup> | `year` |
| `RF_volc` | <img src="https://latex.codecogs.com/gif.latex?\mathrm{RF}_\mathrm{volc}" /> | W m<sup>-2</sup> | `year` |
| `RF_solar` | <img src="https://latex.codecogs.com/gif.latex?\mathrm{RF}_\mathrm{solar}" /> | W m<sup>-2</sup> | `year` |


## Modifying the drivers

To run with custom forcing data, it is easiest to first load the forcing data for a prescribed scenario (say, RCP8.5), and modify the resulting `DataSet`. An example in which the SO2 emissions are set to 0 is given below.

```python
import xarray as xr
from oscar.fct_loadD import load_all_scen
from oscar.fct_wrap import run_model

# load the RCP forcing data
For = load_all_scen(mod_region='RCP_5reg', group_scen=['RCP8.5'], LCC='gross')

# "turn off" the SO2 emissions by replacing them with 0s
For['E_SO2'] = xr.zeros_like(For['E_SO2'])

# rename the scenario, since it is no longer quite RCP8.5
For = For.assign_coords(scen=['RCP8.5_noSO2'])

# make a list of all OSCAR variables that we will ask the model to keep as output it. 
# You could also make your own list of variables and only save these ones.
var_keep = list(OSCAR._processes.keys()) 

# run the model with this custom forcing data
model_output = run_model(OSCAR, (1750, 1750, 2014, 2100), For1=For , mod_region='RCP_5reg', nMC=1, output=True, nt=4, var_keep=var_keep)
```