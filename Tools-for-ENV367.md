This version of OSCAR has been updated with the `env367_tools` module, which contains code for loading and saving model output.

## Loading data

The function `load_model_output` takes a string (the case name) as an input, and loads all the data from that case. It looks for seven files, each named as a the case name followed by `_Par`, `_For_hist`, `_Ini_hist`, `_Out_hist`, `_For_scen`, `_Ini_scen`, and `_Out_scen`. Each contains the associated `DataSet` that is returned in the dictionary output by `run_model`. `load_model_output` will return a dictionary with the same keys as that returned by `load_model_output`, enabling you to load the model output as if you had just run the model, but without waiting for the model to run.

By default, `load_model_output` will look in a shared directory on Adroit which contains the versions of the files you use in class. To instead load your own simulations that you have saved with `save_run_model_output`, you can pass the directory in which your data is stored as a string with the `data_dir` optional argument, ie
```python
from oscar import env37_tools
my_data_from_before = env37_tools.load_model_output('my_simulation_results', data_dir=r'\path\to\my\directory\')
```

## Saving data

To save data, call `env37_tools.save_run_model_output(model_output,case_name,data_dir=path_to_my_directory)`, where `model_output` is the dictionary output by `run_model`, `case_name` is the name for the model run, and `path_to_my_directory` is the path to the directory in which to save the data. The same data can then be loaded using `model_output = env37_tools.load_model_output('my_simulation_results', data_dir=path_to_my_directory)`.