# **Look inside the libraries**

## io_functions <a ID="io"></a> 

In this library you can find all the functions related to the input and output of data. The functions are divided in the following categories:

**General formatting:**

These functions are used to format the output of the code, for the moment they are helping us to print colored lines in the output to detect errors or warnings.

---

```{eval-rst}
.. autoclass:: io_functions.color_list
```

```{eval-rst}
.. autoclass:: io_functions.print_colored
```

---

**Input/Output files:**

These functions are used to read and write files. The input files are stored in the `input` folder as `.txt` files. 

---

```{eval-rst}
.. autoclass:: io_functions.read_input_file
```
---


Once the deconvolution is performed, there are new input files generated that can be used to re-run the analysis workflow using the deconvolved waveforms.

---

```{eval-rst}
.. autoclass:: io_functions.list_to_string
```

```{eval-rst}
.. autoclass:: io_functions.generate_input_file
```
---

In some functions we need to save some results in a file, for example the results of the calibration/charge fit. The output files are stored in the `fit_data` folder as `.txt` files using the following function:

---

```{eval-rst}
.. autoclass:: io_functions.write_output_file
```

---


**Raw data to npy/npz files:**

These functions are used to convert the raw(`.root` or `.dat`) data files to `.npy` or `.npz` files. For example, with raw data stored as `run00/wave0.dat` after running `binary2npy` we will create a folder `run00_ch0` where we will store the `.npy` files and each `.npy` file will be have the name of the variable we are storing (i.e `ADC.npy`, `AveWvf.npy`, `PedSTD.npy`, `Sampling.npy`).

---

```{eval-rst}
.. autoclass:: io_functions.binary2npy
```

```{eval-rst}
.. autoclass:: io_functions.root2npy
```

---

**Dictionaries's Keys:**

These functions are used to check, print and delete the keys of a dictionary. The keys are the names of the variables stored in the dictionary that correspond to the names of the `.npy` files stored before.

---

```{eval-rst}
.. autoclass:: io_functions.check_key
```

```{eval-rst}
.. autoclass:: io_functions.print_keys
```

```{eval-rst}
.. autoclass:: io_functions.delete_keys
```
---


**Load/Save npy/npz files:**

These functions are used to load and save the `.npy` files. Firstly, we have a function used to get the list of preset names that we want to load or save. This output list is used then in the `load/save` functions.

---

```{eval-rst}
.. autoclass:: io_functions.get_preset_list
```

```{eval-rst}
.. autoclass:: io_functions.load_npy
```

```{eval-rst}
.. autoclass:: io_functions.save_proccesed_variables
```
---


## ana_functions <a ID="ana"></a>

**General analysis:**

These functions are used to perform general analysis of the data. For example, we can use the `insert_variable` function to insert a new variable in the dictionary. The `generate_cut_array` function is used to generate the cut array that we will use to select the events that we want to analyze. The `get_units` function is used to get the units of the variables stored in the dictionary.

---

```{eval-rst}
.. autoclass:: ana_functions.insert_variable
```
```{eval-rst}
.. autoclass:: ana_functions.generate_cut_array
```
```{eval-rst}
.. autoclass:: ana_functions.get_units
```

---


**Computing peak/pedestal variables:**

These functions are used to compute the peak and pedestal varibales of the raw waveforms. 

---

```{eval-rst}
.. autoclass:: ana_functions.compute_peak_variables
```
```{eval-rst}
.. autoclass:: ana_functions.compute_pedestal_variables
```
```{eval-rst}
.. autoclass:: ana_functions.compute_pedestal_variables_sliding_window
```
```{eval-rst}
.. autoclass:: ana_functions.compute_pedestal_sliding_windows
```

---

We can also compute the processed waveforms with the pedestal subtracted as well as computing the power spectrum of the waveforms.

---

```{eval-rst}
.. autoclass:: ana_functions.compute_ana_wvfs
```
```{eval-rst}
.. autoclass:: ana_functions.compute_power_spec
```

---

Finally, we are trying to optimize the functions by introducing `numba` libraries. The `shift_ADCs` function is used to shift the ADCs of the waveforms to the pedestal value. The `shift4_numba` function is used to shift the ADCs of the waveforms to the pedestal value using `numba` library.


## wvf_functions <a ID="wvf"></a>

These are more specific functions for analysing the waveforms. 

**Average Waveforms:**

---

```{eval-rst}
.. autoclass:: wvf_functions.average_wvfs
```

```{eval-rst}
.. autoclass:: wvf_functions.expo_average
```

```{eval-rst}
.. autoclass:: wvf_functions.unweighted_average
```

```{eval-rst}
.. autoclass:: wvf_functions.smooth
```

---

**Integration:**

---

```{eval-rst}
.. autoclass:: wvf_functions.find_baseline_cuts
```

```{eval-rst}
.. autoclass:: wvf_functions.find_amp_decrease
```

```{eval-rst}
.. autoclass:: wvf_functions.integrate_wvfs
```

---


## vis_functions <a ID="vis"></a>

These functions are used to visualize the data.

**Individual Events and Waveforms:**

---

```{eval-rst}
.. autoclass:: vis_functions.vis_npy
```

```{eval-rst}
.. autoclass:: vis_functions.vis_compare_wvf
```

---

**Histograms:**

---

```{eval-rst}
.. autoclass:: vis_functions.vis_var_hist
```

```{eval-rst}
.. autoclass:: vis_functions.vis_two_var_hist
```

---


## dec_functions <a ID="dec"></a>

```{eval-rst}
.. autoclass:: dec_functions.generate_SER
```

```{eval-rst}
.. autoclass:: dec_functions.deconvolve
```

```{eval-rst}
.. autoclass:: dec_functions.convolve
```

```{eval-rst}
.. autoclass:: dec_functions.check_array_len
```

```{eval-rst}
.. autoclass:: dec_functions.check_array_even
```

```{eval-rst}
.. autoclass:: dec_functions.conv_func2
```

```{eval-rst}
.. autoclass:: dec_functions.gauss
```

```{eval-rst}
.. autoclass:: dec_functions.fit_gauss
```


## fit_functions <a ID="fit"></a>


```{eval-rst}
.. autoclass:: fit_functions.chi_squared
```

```{eval-rst}
.. autoclass:: fit_functions.pure_scint
```
```{eval-rst}
.. autoclass:: fit_functions.gauss
```
```{eval-rst}
.. autoclass:: fit_functions.gaussian_train
```
```{eval-rst}
.. autoclass:: fit_functions.loggaussian_train
```
```{eval-rst}
.. autoclass:: fit_functions.gaussian
```
```{eval-rst}
.. autoclass:: fit_functions.pmt_spe
```
```{eval-rst}
.. autoclass:: fit_functions.loggaussian
```
```{eval-rst}
.. autoclass:: fit_functions.func
```
```{eval-rst}
.. autoclass:: fit_functions.func2
```

```{eval-rst}
.. autoclass:: fit_functions.logfunc2
```

```{eval-rst}
.. autoclass:: fit_functions.logfunc3
```
```{eval-rst}
.. autoclass:: fit_functions.func3
```
```{eval-rst}
.. autoclass:: fit_functions.scfunc
```
```{eval-rst}
.. autoclass:: fit_functions.gaussian_fit
```
```{eval-rst}
.. autoclass:: fit_functions.gaussian_train_fit
```
```{eval-rst}
.. autoclass:: fit_functions.pmt_spe_fit
```
```{eval-rst}
.. autoclass:: fit_functions.peak_fit
```
```{eval-rst}
.. autoclass:: fit_functions.sipm_fit
```
```{eval-rst}
.. autoclass:: fit_functions.scint_fit
```
```{eval-rst}
.. autoclass:: fit_functions.sc_fit
```
```{eval-rst}
.. autoclass:: fit_functions.fit_wvfs
```
```{eval-rst}
.. autoclass:: fit_functions.get_initial_parameters
```
