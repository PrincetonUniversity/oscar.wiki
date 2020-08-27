Time-invariant parameters, such as the surface albedo, are specified in the `Par0` `DataSet` supplied to `run_model`. If `Par0` is not defined; default values are used. To modify these parameters, load the default parameters with the `load_all_param` function defined in `core_fct.fct_loadP`, update the desired values of the `DataSet`, and pass the updated `DataSet` as the `Par0` option in `run_model`.

### Parameters

Refer to Gasser et al 2017 for the full name of model parameters (Table 3).

Parameters are implicitly defined when creating a model's processes. When OSCAR is run, it does not check whether the needed parameters are actually provided in the `Par` argument. Primary parameters can be loaded with the `load_all_param` function defined in `core_fct.fct_loadP`. Many parameters have several possible values, and these different configurations are defined along the various `mod_` dimensions of the dataset containing the primary parameters. Sets of randomly drawn parameters for Monte Carlo runs can be generated using the `generate_config` function defined in `core_fct.fct_genMC`. More information on each parameter is available in `core_fct.fct_loadP`.

| In code | In papers | Units | Dims | Mods
| --- | --- | --- | --- | --- |
| `a_dic` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{sol}" /> | µmol kg<sup>-1</sup> [ppm m<sup>-3</sup>]<sup>-1</sup> | - | - |
| `mld_0` | <img src="https://latex.codecogs.com/gif.latex?h_{\mathrm{mld},0}" /> | m | - | `mod_Focean_struct` |
| `A_ocean` | <img src="https://latex.codecogs.com/gif.latex?A_\mathrm{ocean}" /> | m<sup>2</sup> | - | `mod_Focean_struct` |
| `To_0` | <img src="https://latex.codecogs.com/gif.latex?T_{S,0}" /> | K | - | `mod_Focean_struct` |
| `v_fg` | <img src="https://latex.codecogs.com/gif.latex?\nu_\mathrm{fg}" /> | yr<sup>-1</sup> | - | `mod_Focean_struct` |
| `p_circ` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{circ}" /> | 1 | `box_osurf` | `mod_Focean_struct` |
| `t_circ` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{circ}" /> | yr | `box_osurf` | `mod_Focean_struct` |
||||||
| `pCO2_is_Pade` | - | `bool` | - | `mod_Focean_chem` |
||||||
| `p_mld` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{mld}" /> | 1 | - | `mod_Focean_trans` |
| `g_mld` | <img src="https://latex.codecogs.com/gif.latex?\gamma_\mathrm{mld}" /> | K<sup>-1</sup> | - | `mod_Focean_trans` |
||||||
| `fert_is_Log` | - | `bool` | - | `mod_Fland_fert` |
| `t_shift` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{shift}" /> | yr | - | - |
||||||
| `npp_0` | <img src="https://latex.codecogs.com/gif.latex?\eta" /> | PgC Mha<sup>-1</sup> yr<sup>-1</sup> | `reg_land, bio_land` | `mod_Fland_preind` |
| `igni_0` | <img src="https://latex.codecogs.com/gif.latex?\iota" /> | yr<sup>-1</sup> | `reg_land, bio_land` | `mod_Efire_preind` |
| `harv_0` | <img src="https://latex.codecogs.com/gif.latex?\epsilon_\mathrm{harv}" /> | yr<sup>-1</sup> | `reg_land, bio_land` | `mod_Eharv_preind` |
| `graz_0` | <img src="https://latex.codecogs.com/gif.latex?\epsilon_\mathrm{graz}" /> | yr<sup>-1</sup> | `reg_land, bio_land` | `mod_Egraz_preind` |
| `mu1_0` | <img src="https://latex.codecogs.com/gif.latex?\mu_1" /> | yr<sup>-1</sup> | `reg_land, bio_land` | `mod_Fland_preind` |
| `mu2_0` | <img src="https://latex.codecogs.com/gif.latex?\mu_2" /> | yr<sup>-1</sup> | `reg_land, bio_land` | `mod_Fland_preind` |
| `muM_0` | <img src="https://latex.codecogs.com/gif.latex?\mu_\mathrm{met}" /> | yr<sup>-1</sup> | `reg_land, bio_land` | `mod_Fland_preind` |
| `rho1_0` | <img src="https://latex.codecogs.com/gif.latex?\rho_1" /> | yr<sup>-1</sup> | `reg_land, bio_land` | `mod_Fland_preind` |
| `rho2_0` | <img src="https://latex.codecogs.com/gif.latex?\rho_2" /> | yr<sup>-1</sup> | `reg_land, bio_land` | `mod_Fland_preind` |
| `p_agb` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{agb}" /> | 1 | `reg_land, bio_land` | `mod_Eluc_agb` |
||||||
| `b_npp` | <img src="https://latex.codecogs.com/gif.latex?\beta_\mathrm{npp}" /> | 1 | `reg_land, bio_land` | `mod_Fland_trans` |
| `b2_npp` | <img src="https://latex.codecogs.com/gif.latex?\tilde{\beta}_\mathrm{npp}" /> | 1 | `reg_land, bio_land` | `mod_Fland_trans` |
| `CO2_cp` | <img src="https://latex.codecogs.com/gif.latex?\mathrm{CO_2}_\mathrm{cp}" /> | ppm | `reg_land, bio_land` | `mod_Fland_trans` |
| `g_nppT` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{npp},T}" /> | K<sup>-1</sup> | `reg_land, bio_land` | `mod_Fland_trans, mod_Fland_fert` |
| `g_nppP` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{npp},P}" /> | [mm yr<sup>-1</sup>]<sup>-1</sup> | `reg_land, bio_land` | `mod_Fland_trans, mod_Fland_fert` |
| `g_rhoT` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{resp},T}" /> | K<sup>-1</sup> | `reg_land, bio_land` | `mod_Fland_trans, mod_Fland_resp` |
| `g_rhoT1` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{resp},T_1}" /> | K<sup>-1</sup> | `reg_land, bio_land` | `mod_Fland_trans, mod_Fland_resp` |
| `g_rhoT2` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{resp},T_2}" /> | K<sup>-2</sup> | `reg_land, bio_land` | `mod_Fland_trans, mod_Fland_resp` |
| `g_rhoP` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{resp},P}" /> | [mm yr<sup>-1</sup>]<sup>-1</sup> | `reg_land, bio_land` | `mod_Fland_trans` |
| `g_igniC` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{igni},C}" /> | ppm<sup>-1</sup> | `reg_land, bio_land` | `mod_Efire_trans` |
| `g_igniT` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{igni},T}" /> | K<sup>-1</sup> | `reg_land, bio_land` | `mod_Efire_trans` |
| `g_igniP` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{igni},P}" /> | [mm yr<sup>-1</sup>]<sup>-1</sup> | `reg_land, bio_land` | `mod_Efire_trans` |
||||||
| `t_hwp` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{hwp}" /> | yr | `box_hwp` | `mod_Ehwp_tau` |
| `w_t_hwp` | - | 1 | - | `mod_Ehwp_speed` |
| `p_hwp_bb` | - | 1 | `box_hwp` | - |
| `p_hwp` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{hwp}" /> | 1 | `reg_land, bio_land, box_hwp` | `mod_Ehwp_bb` |
||||||
| `a_bb` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{bb}" /> | Tg<i>X</i> PgC<sup>-1</sup> | `reg_land, bio_land, spc_bb` | - |
||||||
| `Cfroz_0` | <img src="https://latex.codecogs.com/gif.latex?C_{\mathrm{froz},0}}" /> | PgC | `reg_pf` | `mod_Epf_main` |
| `w_clim_pf` | <img src="https://latex.codecogs.com/gif.latex?\omega_{T_\mathrm{pf}}}" /> | 1 | `reg_pf` | `mod_Epf_main` |
| `g_respT_pf` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{pf},T_1}}" /> | K<sup>-1</sup> | `reg_pf` | `mod_Epf_main` |
| `g_respT2_pf` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{pf},T_2}}" /> | K<sup>-2</sup> | `reg_pf` | `mod_Epf_main` |
| `k_resp_pf` | <img src="https://latex.codecogs.com/gif.latex?\kappa_\mathrm{resp,pf}}" /> | 1 | `reg_pf` | `mod_Epf_main` |
| `pthaw_min` | <img src="https://latex.codecogs.com/gif.latex?p_\mathrm{thaw,min}}" /> | 1 | `reg_pf` | `mod_Epf_main` |
| `g_pthaw` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{p_\mathrm{thaw}}}" /> | K<sup>-1</sup> | `reg_pf` | `mod_Epf_main` |
| `k_pthaw` | <img src="https://latex.codecogs.com/gif.latex?\kappa_{p_\mathrm{thaw}}}" /> | 1 | `reg_pf` | `mod_Epf_main` |
| `v_thaw` | <img src="https://latex.codecogs.com/gif.latex?\nu_\mathrm{thaw}}" /> | yr<sup>-1</sup> | `reg_pf` | `mod_Epf_main` |
| `v_froz` | <img src="https://latex.codecogs.com/gif.latex?\nu_\mathrm{froz}}" /> | yr<sup>-1</sup> | `reg_pf` | `mod_Epf_main` |
| `p_pf_thaw` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{thaw}}" /> | 1 | `reg_pf, box_thaw` | `mod_Epf_main` |
| `t_pf_thaw` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{thaw}}" /> | yr | `reg_pf, box_thaw` | `mod_Epf_main` |
| `p_pf_inst` | - | 1 | - | - |
| `p_pf_CH4` | - | 1 | - | `mod_Epf_CH4` |
||||||
| `ewet_0` | <img src="https://latex.codecogs.com/gif.latex?e_{\mathrm{wet},0}" /> | TgC yr<sup>-1</sup> | `reg_land` | `mod_Ewet_preind` |
| `Awet_0` | <img src="https://latex.codecogs.com/gif.latex?A_{\mathrm{wet},0}" /> | Mha | `reg_land` | `mod_Ewet_preind` |
| `p_wet` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{wet}" /> | 1 | `reg_land, bio_land` | `mod_Ewet_preind` |
| `g_wetC` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{wet},C}" /> | ppm<sup>-1</sup> | `reg_land` | `mod_Awet_trans` |
| `g_wetT` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{wet},T}" /> | K<sup>-1</sup> | `reg_land` | `mod_Awet_trans` |
| `g_wetP` | <img src="https://latex.codecogs.com/gif.latex?\gamma_{\mathrm{wet},P}" /> | [mm yr<sup>-1</sup>]<sup>-1</sup> | `reg_land` | `mod_Awet_trans` |
||||||
| `a_CO2` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{atm}^\mathrm{CO_2}" /> | PgC ppm<sup>-1</sup> | - | - |
| `a_CH4` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{atm}^\mathrm{CH_4}" /> | TgC ppb<sup>-1</sup> | - | - |
| `a_N2O` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{atm}^\mathrm{N_2O}" /> | TgC ppb<sup>-1</sup> | - | - |
| `a_Xhalo` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{atm}^X" /> | Gg ppt<sup>-1</sup> | `spc_halo` | - |
| `a_SO4` | - | Tg TgS<sup>-1</sup> | - | - |
| `a_POM` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{OM}^\mathrm{OC}" /> | Tg TgC<sup>-1</sup> | - | `mod_POA_conv` |
| `a_NO3` | - | Tg TgN<sup>-1</sup> | - | - |
| `CO2_0` | <img src="https://latex.codecogs.com/gif.latex?\mathrm{CO_2}_0" /> | ppm | - | - |
| `CH4_0` | <img src="https://latex.codecogs.com/gif.latex?\mathrm{CH_4}_0" /> | ppb | - | - |
| `N2O_0` | <img src="https://latex.codecogs.com/gif.latex?\mathrm{N_2O}_0" /> | ppb | - | - |
| `Xhalo_0` | <img src="https://latex.codecogs.com/gif.latex?X_0" />  | ppt | `spc_halo` | - |
| `p_CH4geo` | - | 1 | - | - |
||||||
| `g_ageair` | <img src="https://latex.codecogs.com/gif.latex?\gamma_\mathrm{age}" /> | K<sup>-1</sup> | - | `mod_Fhv_ageair` |
||||||
| `w_t_OH` | - | 1 | - | - |
| `w_t_hv` | - | 1 | - | - |
||||||
| `t_OH_CH4` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{OH}^\mathrm{CH_4}" /> | yr | - | `mod_Foh_tau` |
| `t_hv_CH4` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{h\nu}^\mathrm{CH_4}" /> | yr | - | - |
| `t_soil_CH4` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{soil}^\mathrm{CH_4}" /> | yr | - | - |
| `t_ocean_CH4` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{ocean}^\mathrm{CH_4}" /> | yr | - | - |
||||||
| `x_OH_Ta` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{T_A}^\mathrm{OH}" /> | 1 | - | `mod_Foh_trans` |
| `x_OH_Qa` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{Q_A}^\mathrm{OH}" /> | 1 | - | `mod_Foh_trans` |
| `x_OH_O3s` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{O_3s}^\mathrm{OH}" /> | 1 | - | `mod_Foh_trans` |
| `x_OH_CH4` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{CH4}^\mathrm{OH}" /> | 1 | - | `mod_Foh_trans` |
| `x_OH_NOX` | <img src="https://latex.codecogs.com/gif.latex?\tilde{\chi}_\mathrm{NO_x}^\mathrm{OH}" /> | 1 | - | `mod_Foh_trans` |
| `x_OH_CO` | <img src="https://latex.codecogs.com/gif.latex?\tilde{\chi}_\mathrm{CO}^\mathrm{OH}" /> | 1 | - | `mod_Foh_trans` |
| `x_OH_VOC` | <img src="https://latex.codecogs.com/gif.latex?\tilde{\chi}_\mathrm{VOC}^\mathrm{OH}" /> | 1 | - | `mod_Foh_trans` |
| `x2_OH_NOX` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{NO_x}^\mathrm{OH}" /> | [TgN yr<sup>-1</sup>]<sup>-1</sup> | - | `mod_Foh_trans` |
| `x2_OH_CO` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{CO}^\mathrm{OH}" /> | [TgC yr<sup>-1</sup>]<sup>-1</sup> | - | `mod_Foh_trans` |
| `x2_OH_VOC` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{VOC}^\mathrm{OH}" /> | [Tg yr<sup>-1</sup>]<sup>-1</sup> | - | `mod_Foh_trans` |
| `w_clim_Ta` | <img src="https://latex.codecogs.com/gif.latex?\kappa_\mathrm{T_A}" /> | 1 | - | - |
| `k_Qa` | <img src="https://latex.codecogs.com/gif.latex?\kappa_\mathrm{Q_A}" /> | 1 | - | - |
| `Ta_0` | <img src="https://latex.codecogs.com/gif.latex?T_{A,0}" /> | K | - | - |
| `k_svp` | <img src="https://latex.codecogs.com/gif.latex?\kappa_\mathrm{svp}" /> | 1 | - | - |
| `T_svp` | <img src="https://latex.codecogs.com/gif.latex?T_\mathrm{svp}" /> | K | - | - |
| `O3s_0` | <img src="https://latex.codecogs.com/gif.latex?\mathrm{O_3s}_0" /> | DU | - | - |
| `Enat_NOX` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{nat}^\mathrm{NO_x}" /> | TgN yr<sup>-1</sup> | - | - |
| `Enat_CO` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{nat}^\mathrm{CO}" /> | TgC yr<sup>-1</sup> | - | - |
| `Enat_VOC` | <img src="https://latex.codecogs.com/gif.latex?E_\mathrm{nat}^\mathrm{VOC}" /> | Tg yr<sup>-1</sup> | - | - |
| `kOH_is_Log` | - | `bool` | - | `mod_Foh_fct` |
||||||
| `t_hv_N2O` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{h\nu}^\mathrm{N_2O}" /> | yr | - | `mod_Fhv_tau` |
||||||
| `x_hv_N2O` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{N2O}^\mathrm{h\nu}" /> | 1 | - | `mod_Fhv_trans` |
| `x_hv_EESC` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{EESC}^\mathrm{h\nu}" /> | 1 | - | `mod_Fhv_trans` |
| `x_hv_age` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{age}^\mathrm{h\nu}" /> | 1 | - | `mod_Fhv_trans` |
||||||
| `t_OH_Xhalo` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{OH}^X}" /> | yr | `spc_halo` | - |
| `t_hv_Xhalo` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{h\nu}^X}" /> | yr | `spc_halo` | - |
| `t_other_Xhalo` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{othr}^X}" /> | yr | `spc_halo` | - |
||||||
| `p_reg_slcf` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{reg}" /> | 1 | `reg_land, reg_slcf` | - |
||||||
| `w_reg_NOX` | <img src="https://latex.codecogs.com/gif.latex?\omega_\mathrm{NO_x}" /> | 1 | `reg_slcf` | `mod_O3t_regsat` |
| `w_reg_CO` | <img src="https://latex.codecogs.com/gif.latex?\omega_\mathrm{CO}" /> | 1 | `reg_slcf` | `mod_O3t_regsat` |
| `w_reg_VOC` | <img src="https://latex.codecogs.com/gif.latex?\omega_\mathrm{VOC}" /> | 1 | `reg_slcf` | `mod_O3t_regsat` |
||||||
| `x_O3t_CH4` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{CH_4}^\mathrm{O_3t}" /> | DU | - | `mod_O3t_emis` |
| `x_O3t_NOX` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{NO_x}^\mathrm{O_3t}" /> | DU [TgN yr<sup>-1</sup>]<sup>-1</sup>  | - | `mod_O3t_emis` |
| `x_O3t_CO` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{CO}^\mathrm{O_3t}" /> | DU [TgC yr<sup>-1</sup>]<sup>-1</sup> | - | `mod_O3t_emis` |
| `x_O3t_VOC` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{VOC}^\mathrm{O_3t}" /> | DU [Tg yr<sup>-1</sup>]<sup>-1</sup> | - | `mod_O3t_emis` |
| `G_O3t` | <img src="https://latex.codecogs.com/gif.latex?\Gamma_\mathrm{O_3t}" /> | DU K<sup>-1</sup> | - | `mod_O3t_clim` |
||||||
| `t_lag` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{lag}" /> | yr | - | - |
| `p_fracrel` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{rel}^X" /> | 1 | `spc_halo` | `mod_O3s_fracrel` |
| `k_Br_Cl` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{Cl}^\mathrm{Br}" /> | 1 | - | - |
| `n_Cl` | <img src="https://latex.codecogs.com/gif.latex?n_\mathrm{Cl}^X}" /> | 1 | `spc_halo` | - |
| `n_Br` | <img src="https://latex.codecogs.com/gif.latex?n_\mathrm{Br}^X}" /> | 1 | `spc_halo` | - |
| `EESC_x` | <img src="https://latex.codecogs.com/gif.latex?\mathrm{EESC}_\times" /> | ppt | - | - |
| `k_EESC_N2O` | <img src="https://latex.codecogs.com/gif.latex?\frac{\chi_\mathrm{N2O}^\mathrm{O_3s}}{\chi_\mathrm{EESC}^\mathrm{O_3s}}" /> | ppt ppb<sup>-1</sup> | - | `mod_O3s_nitrous, mod_O3s_fracrel` |
||||||
| `x_O3s_EESC` | <img src="https://latex.codecogs.com/gif.latex?\chi_\mathrm{EESC}^\mathrm{O_3s}" /> | DU ppt<sup>-1</sup> | - | `mod_O3s_trans` |
| `G_O3s` | <img src="https://latex.codecogs.com/gif.latex?\Gamma_\mathrm{O_3s}" /> | DU K<sup>-1</sup> | - | `mod_O3s_trans` |
||||||
| `w_reg_SO2` | <img src="https://latex.codecogs.com/gif.latex?\omega_\mathrm{SO_2}" /> | 1 | `reg_slcf` | `mod_SO4_regsat` |
| `w_reg_OC` | <img src="https://latex.codecogs.com/gif.latex?\omega_\mathrm{OC}" /> | 1 | `reg_slcf` | `mod_POA_regsat` |
| `w_reg_BC` | <img src="https://latex.codecogs.com/gif.latex?\omega_\mathrm{BC}" /> | 1 | `reg_slcf` | `mod_BC_regsat` |
||||||
| `t_SO2` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{SO_2}" /> | yr | - | `mod_SO4_load` |
| `t_DMS` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{DMS}" /> | yr | - | `mod_SO4_load` |
| `G_SO4` | <img src="https://latex.codecogs.com/gif.latex?\Gamma_\mathrm{SO_4}" /> | Tg K<sup>-1</sup> | - | `mod_SO4_load` |
| `t_OMff` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{OM,ff}" /> | yr | - | `mod_POA_load` |
| `t_OMbb` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{OM,bb}" /> | yr | - | `mod_POA_load` |
| `G_POA` | <img src="https://latex.codecogs.com/gif.latex?\Gamma_\mathrm{POA}" /> | Tg K<sup>-1</sup> | - | `mod_POA_load` |
| `t_BCff` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{BC,ff}" /> | yr | - | `mod_BC_load` |
| `t_BCbb` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{BC,bb}" /> | yr | - | `mod_BC_load` |
| `G_BC` | <img src="https://latex.codecogs.com/gif.latex?\Gamma_\mathrm{BC}" /> | Tg K<sup>-1</sup> | - | `mod_BC_load` |
| `t_NOX` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{NO_x}" /> | yr | - | `mod_NO3_load` |
| `t_NH3` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{NH_3}" /> | yr | - | `mod_NO3_load` |
| `G_NO3` | <img src="https://latex.codecogs.com/gif.latex?\Gamma_\mathrm{NO_3}" /> | Tg K<sup>-1</sup> | - | `mod_NO3_load` |
| `t_VOC` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{VOC}" /> | yr | - | `mod_SOA_load` |
| `t_BVOC` | <img src="https://latex.codecogs.com/gif.latex?\tau_\mathrm{BVOC}" /> | yr | - | `mod_SOA_load` |
| `G_SOA` | <img src="https://latex.codecogs.com/gif.latex?\Gamma_\mathrm{SOA}" /> | Tg K<sup>-1</sup> | - | `mod_SOA_load` |
| `t_dust` | - | yr | - | `mod_Mdust_load` |
| `G_dust` | - | Tg K<sup>-1</sup> | - | `mod_Mdust_load` |
| `t_salt` | - | yr | - | `mod_Msalt_load` |
| `G_salt` | - | Tg K<sup>-1</sup> | - | `mod_Msalt_load` |
||||||
| `p_sol_SO4` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{sol}^\mathrm{SO_4}" /> | 1 | - | `mod_RFcloud_solub` |
| `p_sol_POA` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{sol}^\mathrm{POA}" /> | 1 | - | `mod_RFcloud_solub` |
| `p_sol_BC` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{sol}^\mathrm{BC}" /> | 1 | - | `mod_RFcloud_solub` |
| `p_sol_NO3` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{sol}^\mathrm{NO_3}" /> | 1 | - | `mod_RFcloud_solub` |
| `p_sol_SOA` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{sol}^\mathrm{SOA}" /> | 1 | - | `mod_RFcloud_solub` |
| `p_sol_dust` | - | 1 | - | `mod_RFcloud_solub` |
| `p_sol_salt` | - | 1 | - | `mod_RFcloud_solub` |
||||||
| `rf_CO2` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{rf}^\mathrm{CO_2}" /> | W m<sup>-2</sup> | - | - |
| `rf_CH4` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{rf}^\mathrm{CH_4}" /> | W m<sup>-2</sup> ppb<sup>-0.5</sup> | - | - |
| `rf_N2O` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{rf}^\mathrm{N_2O}" /> | W m<sup>-2</sup> ppb<sup>-0.5</sup> | - | - |
| `k_rf_H2Os` | <img src="https://latex.codecogs.com/gif.latex?\frac{\alpha_\mathrm{rf}^\mathrm{H_2Os}}{\alpha_\mathrm{rf}^\mathrm{CH_4}}" /> | 1 | - | - |
| `rf_Xhalo` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{rf}^X" /> | W m<sup>-2</sup> ppt<sup>-1</sup> | `spc_halo` | - |
||||||
| `rf_O3t` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{rf}^\mathrm{O_3t}" /> | W m<sup>-2</sup> DU<sup>-1</sup> | - | `mod_O3t_radeff` |
| `rf_O3s` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{rf}^\mathrm{O_3s}" /> | W m<sup>-2</sup> DU<sup>-1</sup> | - | `mod_O3s_radeff` |
||||||
| `rf_SO4` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{rf}^\mathrm{SO_4}" /> | W m<sup>-2</sup> Tg<sup>-1</sup> | - | `mod_SO4_radeff` |
| `rf_POA` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{rf}^\mathrm{POA}" /> | W m<sup>-2</sup> Tg<sup>-1</sup> | - | `mod_POA_radeff` |
| `rf_BC` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{rf}^\mathrm{BC}" /> | W m<sup>-2</sup> Tg<sup>-1</sup> | - | `mod_BC_radeff` |
| `rf_NO3` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{rf}^\mathrm{NO_3}" /> | W m<sup>-2</sup> Tg<sup>-1</sup> | - | `mod_NO3_radeff` |
| `rf_SOA` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{rf}^\mathrm{SOA}" /> | W m<sup>-2</sup> Tg<sup>-1</sup> | - | `mod_SOA_radeff` |
| `rf_dust` | - | W m<sup>-2</sup> Tg<sup>-1</sup> | - | - |
| `rf_salt` | - | W m<sup>-2</sup> Tg<sup>-1</sup> | - | - |
||||||
| `k_adj_BC` | <img src="https://latex.codecogs.com/gif.latex?\kappa_\mathrm{adj}^\mathrm{BC}" /> | 1 | - | `mod_BC_adjust` |
||||||
| `Phi_0` | <img src="https://latex.codecogs.com/gif.latex?\Phi" /> | W m<sup>-2</sup> | - | `mod_RFcloud_erf, mod_RFcloud_solub` |
| `AERsol_0` | <img src="https://latex.codecogs.com/gif.latex?\mathrm{AER}_{\mathrm{sol},0}" /> | Tg | - | `mod_RFcloud_solub, mod_RFcloud_erf, mod_RFcloud_preind` |
||||||
| `p_reg_bcsnow` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{reg}" /> | 1 | `reg_land, reg_bcsnow` | - |
||||||
| `w_reg_bcsnow` | <img src="https://latex.codecogs.com/gif.latex?\omega_\mathrm{BCsnow}" /> | 1 | `reg_bcsnow` | `mod_RFbcsnow_reg` |
| `rf_bcsnow` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{rf}^\mathrm{BCsnow}" /> | W m<sup>-2</sup> [TgC yr<sup>-1</sup>]<sup>-1</sup> | - | `mod_RFbcsnow_rf` |
||||||
| `p_trans` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{trans}" /> | 1 | - | - |
| `alpha_alb` | <img src="https://latex.codecogs.com/gif.latex?\alpha_\mathrm{alb}" /> | 1 | `reg_land, bio_land` | `mod_RFlcc_alb, mod_RFlcc_flux, mod_RFlcc_cover` |
| `F_rsds` | <img src="https://latex.codecogs.com/gif.latex?\phi_\mathrm{rsds}" /> | W m<sup>-2</sup> | `reg_land` | `mod_RFlcc_flux` |
||||||
| `w_warm_volc` | <img src="https://latex.codecogs.com/gif.latex?\kappa_\mathrm{warm}^\mathrm{volc}" /> | 1 | - | - |
| `w_warm_bcsnow` | <img src="https://latex.codecogs.com/gif.latex?\kappa_\mathrm{warm}^\mathrm{BCsnow}" /> | 1 | - | `mod_RFbcsnow_warmeff` |
| `w_warm_lcc` | <img src="https://latex.codecogs.com/gif.latex?\kappa_\mathrm{warm}^\mathrm{LCC}" /> | 1 | - | `mod_RFlcc_warmeff` |
|||||||
| `p_atm_CO2` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{atm}^\mathrm{CO_2}" /> | 1 | - | `mod_Pg_radfact` |
| `p_atm_nonCO2` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{atm}^\mathrm{noCO_2}" /> | 1 | - | `mod_Pg_radfact` |
| `p_atm_O3t` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{atm}^\mathrm{O_3t}" /> | 1 | - | `mod_Pg_radfact` |
| `p_atm_strat` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{atm}^\mathrm{strat}" /> | 1 | - | `mod_Pg_radfact` |
| `p_atm_scatter` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{atm}^\mathrm{scatter}" /> | 1 | - | `mod_Pg_radfact` |
| `p_atm_absorb` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{atm}^\mathrm{absorb}" /> | 1 | - | `mod_Pg_radfact` |
| `p_atm_cloud` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{atm}^\mathrm{cloud}" /> | 1 | - | `mod_Pg_radfact` |
| `p_atm_alb` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{atm}^\mathrm{alb}" /> | 1 | - | `mod_Pg_radfact` |
| `p_atm_solar` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{atm}^\mathrm{solar}" /> | 1 | - | `mod_Pg_radfact` |
||||||
| `lambda_0` | <img src="https://latex.codecogs.com/gif.latex?\lambda" /> | K [W m<sup>-2</sup>]<sup>-1</sup> | - | `mod_Tg_resp` |
| `Th_g` | <img src="https://latex.codecogs.com/gif.latex?\frac{\tau_{T_G}}{\lambda}" /> | yr W m<sup>-2</sup> K<sup>-1</sup> | - | `mod_Tg_resp` |
| `Th_d` | <img src="https://latex.codecogs.com/gif.latex?\frac{\tau_{T_D}}{\lambda}" /> | yr W m<sup>-2</sup> K<sup>-1</sup> | - | `mod_Tg_resp` |
| `th_0` | <img src="https://latex.codecogs.com/gif.latex?\frac{\theta}{\lambda}" /> | W m<sup>-2</sup> K<sup>-1</sup> | - | `mod_Tg_resp` |
| `w_clim_Tl` | <img src="https://latex.codecogs.com/gif.latex?\omega_{T_L}" /> | 1 | `reg_land` | `mod_Tl_pattern, mod_Tg_resp` |
| `w_clim_To` | <img src="https://latex.codecogs.com/gif.latex?\omega_{T_S}" /> | 1 | - | `mod_Tl_pattern, mod_Tg_resp` |
||||||
| `a_prec` | <img src="https://latex.codecogs.com/gif.latex?\alpha_{P_G}" /> | mm yr<sup>-1</sup> K<sup>-1</sup> | - | `mod_Pg_resp` |
| `b_prec` | <img src="https://latex.codecogs.com/gif.latex?\beta_{P_G}" /> | mm yr<sup>-1</sup> [W m<sup>-2</sup>]<sup>-1</sup> | - | `mod_Pg_resp` |
| `w_clim_Pl` | <img src="https://latex.codecogs.com/gif.latex?\omega_{P_L}" /> | 1 | `reg_land` | `mod_Pl_pattern, mod_Pg_resp` |
||||||
| `p_ohc` | <img src="https://latex.codecogs.com/gif.latex?\pi_\mathrm{ohc}" /> | 1 | - | - |
||||||
| `pH_is_Log` | - | `bool` | - | `mod_pH_fct` |