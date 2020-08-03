The physical processes modeled by OSCAR are defined in the `fct_process` module. To get a sense for how these processes utilize the driving data we specify and the variables OSCAR simulates, we can take a look at the following snippets of code from `fct_process.py`.

## Ocean - > atmosphere CO2 flux

First, we can look out how the ocean -> atmosphere flux of CO2 is calculated.

```python
D_Fout = OSCAR.process('D_Fout', ('D_pCO2',), lambda Var, Par: Eq__D_Fout(Var, Par), units='PgC yr-1')
def Eq__D_Fout(Var, Par):
    return Par.p_circ * Par.v_fg * Par.a_CO2 * Var.D_pCO2
```

The first line of code defines a `process`, in which the variable `D_Fout` (the change in carbon flux from the ocean to the atmosphere, the first argument to `.process`) is calculated. The second argument specifies that the only variable it is a function of is `D_pCO2`, which OSCAR also solves for at each timestep.

The equation `Eq__D_Fout` defines how `D_Fout` is actually calculated. Instead of taking `D_pCO2` as an input, it takes two `DataSet`s: `Var`, which contains all the variables OSCAR is solving for, and `Par`, which contains the parameters we specify for the simulation. We can see that the flux is defined as the product of the partial pressure along with three parameters, which include the gas "exchange speed" `v_fg`.

## Atmospheric methane concentration

Other variables are integrated in time, such as the concentration of CH4.

```python
D_CH4 = OSCAR.process('D_CH4', ('D_CH4', 'E_CH4', 'D_Ewet', 'D_Ebb', 'D_Epf_CH4', 'D_Fsink_CH4'), lambda Var, Par, **Int_args: DiffEq__D_CH4(Var, Par, **Int_args), units='ppb')
def DiffEq__D_CH4(Var, Par, Int=Int_dflt, dt=1.):
    v = 1 / Par.w_t_OH / Par.t_OH_CH4 + 1 / Par.w_t_hv / Par.t_hv_CH4 + 1 / Par.t_soil_CH4 + 1 / Par.t_ocean_CH4
    return Int(Var.D_CH4, v, 1/Par.a_CH4 * ((Var.E_CH4 + Var.D_Ewet + Var.D_Ebb.sel({'spc_bb':'CH4'}, drop=True).sum('bio_land', min_count=1)).sum('reg_land', min_count=1) + Var.D_Epf_CH4.sum('reg_pf', min_count=1) - Var.D_Fsink_CH4), dt)
```

Here, the new value of `D_CH4` will depend on its previous value, and the change in `D_CH4` is dependent on a number of variables involving CH4 (`D_CH4`, `E_CH4`, `D_Ewet`, `D_Ebb`, `D_Epf_CH4`, and `D_Fsink_CH4`).