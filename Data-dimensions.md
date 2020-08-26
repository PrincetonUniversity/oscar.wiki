Here is a table summerizing the various dimensions over which OSCAR's input, internal and output data may be defined. Additional dimensions can be added freely to the `Ini`, `For` and/or `Par` arguments, in which case they will be conserved throughout the run, which allows easily parallelizing experiments (e.g. scenarios). This can be heavy on the memory, however.

| Dims | Description |
| --- | --- |
| `year` | time axis |
| `config` | Monte Carlo elements |
| `box_osurf` | pools for the surface ocean carbon cycling |
| `reg_land` | land carbon-cycle regions |
| `reg_pf` | regions specific to the permafrost module |
| `bio_land` | land carbon-cycle biomes |
| `bio_from` | origine biomes of the land-use perturbations |
| `bio_to` | destination biomes of the land-use perturbations |
| `box_hwp` | pools of harvested wood products  |
| `box_thaw` | pools of thawed permafrost |
| `spc_bb` | species from biomass burning |
| `spc_halo` | species of halogenated compounds |
| `reg_slcf` | regions specific to SLCF regional saturation effects |
| `reg_bcsnow` | regions specific to Black Carbon deposition on snow |
