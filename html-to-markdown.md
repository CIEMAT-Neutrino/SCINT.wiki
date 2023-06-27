     Look inside the libraries - CYTHON TOOLS 1.1 documentation    body { --color-code-background: #f8f8f8; --color-code-foreground: black; } @media not print { body\[data-theme="dark"\] { --color-code-background: #202020; --color-code-foreground: #d0d0d0; } @media (prefers-color-scheme: dark) { body:not(\[data-theme="light"\]) { --color-code-background: #202020; --color-code-foreground: #d0d0d0; } } } document.body.dataset.theme = localStorage.getItem("theme") || "auto"; Contents Menu Expand Light mode Dark mode Auto light/dark mode  

Hide navigation sidebar

Hide table of contents sidebar

Toggle site navigation sidebar

[

CYTHON TOOLS 1.1 documentation

](index.html)

Toggle Light / Dark / Auto color theme

Toggle table of contents sidebar

[CYTHON TOOLS 1.1 documentation](index.html)

  

*   [**Introduction**](Intro.html)
*   [**Look inside the libraries**](#)

[Back to top](#)

Toggle Light / Dark / Auto color theme

Toggle table of contents sidebar

**Look inside the libraries**[#](#look-inside-the-libraries "Permalink to this heading")
========================================================================================

io\_functions [#](#io-functions "Permalink to this heading")
------------------------------------------------------------

In this library you can find all the functions related to the input and output of data. The functions are divided in the following categories:

**General formatting:**

These functions are used to format the output of the code, for the moment they are helping us to print colored lines in the output to detect errors or warnings.

* * *

_class_ io\_functions.color\_list(_color_)[\[source\]](_modules/io_functions.html#color_list)[#](#io_functions.color_list "Permalink to this definition")

Function which returns the color in ascii.

_class_ io\_functions.print\_colored(_string_, _color_, _bold\=False_, _end\='\\n'_)[\[source\]](_modules/io_functions.html#print_colored)[#](#io_functions.print_colored "Permalink to this definition")

Print a string in a specific color.

* * *

**Input/Output files:**

These functions are used to read and write files. The input files are stored in the `input` folder as `.txt` files.

* * *

_class_ io\_functions.read\_input\_file(_input_, _path\='../input/'_, _debug\=False_)[\[source\]](_modules/io_functions.html#read_input_file)[#](#io_functions.read_input_file "Permalink to this definition")

Obtain the information stored in a .txt input file to load the runs and channels needed.

* * *

Once the deconvolution is performed, there are new input files generated that can be used to re-run the analysis workflow using the deconvolved waveforms.

* * *

_class_ io\_functions.list\_to\_string(_input\_list_)[\[source\]](_modules/io_functions.html#list_to_string)[#](#io_functions.list_to_string "Permalink to this definition")

Convert a list to a string to be written in a .txt file Used in generate\_input\_file.

_class_ io\_functions.generate\_input\_file(_input\_file_, _info_, _path\='../input/'_, _label\=''_, _debug\=False_)[\[source\]](_modules/io_functions.html#generate_input_file)[#](#io_functions.generate_input_file "Permalink to this definition")

Generate a .txt file with the information needed to load the runs and channels. Used when deconvolving signals to be able to re-start the analysis workflow with the deconvolved waveforms.

* * *

In some functions we need to save some results in a file, for example the results of the calibration/charge fit. The output files are stored in the `fit_data` folder as `.txt` files using the following function:

* * *

_class_ io\_functions.write\_output\_file(_run_, _ch_, _output_, _filename_, _info_, _header\_list_, _extra\_tab\=\[\]_, _not\_saved\=\[1\]_, _path\='../fit\_data/'_)[\[source\]](_modules/io_functions.html#write_output_file)[#](#io_functions.write_output_file "Permalink to this definition")

General function to write a txt file with the outputs obtained. The file name is defined by the given “filename” variable + \_chX. If the file existed previously it appends the new fit values (it save the run for each introduced row) By default we dont save the height of the fitted gaussian in the txt.

* * *

**Raw data to npy/npz files:**

These functions are used to convert the raw(`.root` or `.dat`) data files to `.npy` or `.npz` files. For example, with raw data stored as `run00/wave0.dat` after running `binary2npy` we will create a folder `run00_ch0` where we will store the `.npy` files and each `.npy` file will be have the name of the variable we are storing (i.e `ADC.npy`, `AveWvf.npy`, `PedSTD.npy`, `Sampling.npy`).

* * *

_class_ io\_functions.binary2npy(_runs_, _channels_, _info\={}_, _debug\=True_, _compressed\=True_, _header\_lines\=6_, _force\=False_)[\[source\]](_modules/io_functions.html#binary2npy)[#](#io_functions.binary2npy "Permalink to this definition")

Dumper from binary format to npy tuples. Input are binary input file path and npy outputfile as strings. Depends numpy.

_class_ io\_functions.root2npy(_runs_, _channels_, _info\={}_, _debug\=False_)[\[source\]](_modules/io_functions.html#root2npy)[#](#io_functions.root2npy "Permalink to this definition")

Dumper from .root format to npy tuples. Input are root input file path and npy outputfile as strings. Depends on uproot, awkward and numpy. Size increases x2 times. NEEDS UPDATE!! (see binary2npy)

* * *

**Dictionaries’s Keys:**

These functions are used to check, print and delete the keys of a dictionary. The keys are the names of the variables stored in the dictionary that correspond to the names of the `.npy` files stored before.

* * *

_class_ io\_functions.check\_key(_OPT_, _key_)[\[source\]](_modules/io_functions.html#check_key)[#](#io_functions.check_key "Permalink to this definition")

Checks if the given key is included in the dictionary OPT. Returns a bool. (True if it finds the key)

_class_ io\_functions.print\_keys(_my\_runs_)[\[source\]](_modules/io_functions.html#print_keys)[#](#io_functions.print_keys "Permalink to this definition")

Prints the keys of the run\_dict which can be accesed with run\_dict\[runs\]\[channels\]\[BRANCH\]

_class_ io\_functions.delete\_keys(_my\_runs_, _keys_)[\[source\]](_modules/io_functions.html#delete_keys)[#](#io_functions.delete_keys "Permalink to this definition")

Delete the keys list introduced as 2nd variable

* * *

**Load/Save npy/npz files:**

These functions are used to load and save the `.npy` files. Firstly, we have a function used to get the list of preset names that we want to load or save. This output list is used then in the `load/save` functions.

* * *

_class_ io\_functions.get\_preset\_list(_my\_run_, _path_, _folder_, _preset_, _option_, _debug\=False_)[\[source\]](_modules/io_functions.html#get_preset_list)[#](#io_functions.get_preset_list "Permalink to this definition")

Return as output presets lists for load/save npy files.

**VARIABLES**:

*   my\_run: my\_runs\[run\]\[ch\]
    
*   path: saving path
    
*   folder: saving in/out folder
    
*   preset:
    
    1.  “ALL”: all the existing keys/branches
        
    2.  “ANA”: only Ana keys/branches (removing RAW info)
        
    3.  “INT”: only Charge\*, Ave\* keys/branches
        
    4.  “RAW”: only Raw information i.e loaded from Raw2Np + Raw\* keys
        
    5.  “EVA”: all the existing keys/branches EXCEPT ADC
        
    6.  “DEC”: only DEC info i.e Wiener\*, Gauss\*, Dec\* or Charge\* keys
        
    7.  “CAL”: only Charge\* keys
        
*   option:
    
    1.  “LOAD”: takes the os.listdir(path+folder) as brach\_list (IN)
        
    2.  “SAVE”: takes the my\_run.keys() as branch list (OUT)
        

_class_ io\_functions.load\_npy(_runs_, _channels_, _preset\=''_, _branch\_list\=\[\]_, _info\={}_, _debug\=False_, _compressed\=True_)[\[source\]](_modules/io_functions.html#load_npy)[#](#io_functions.load_npy "Permalink to this definition")

Structure: run\_dict\[runs\]\[channels\]\[BRANCH\] Loads the selected channels and runs, for simplicity, all runs must have the same number of channels Presets can be used to only load a subset of desired branches. ALL is default.

_class_ io\_functions.save\_proccesed\_variables(_my\_runs_, _preset\=''_, _branch\_list\=\[\]_, _info\={}_, _force\=False_, _debug\=False_, _compressed\=True_)[\[source\]](_modules/io_functions.html#save_proccesed_variables)[#](#io_functions.save_proccesed_variables "Permalink to this definition")

Saves the processed variables an npx file.

**VARIABLES**:

*   my\_runs: dictionary with the runs and channels to be saved
    
*   preset: preset to be used to save the variables
    
*   branch\_list: list of branches to be saved
    
*   info: dictionary with the path and month to be used
    
*   force: if True, the files will be overwritten
    
*   debug: if True, the function will print the branches that are being saved
    
*   compressed: if True, the files will be saved as npz, if False, as npy
    

* * *

ana\_functions [#](#ana-functions "Permalink to this heading")
--------------------------------------------------------------

**General analysis:**

These functions are used to perform general analysis of the data. For example, we can use the `insert_variable` function to insert a new variable in the dictionary. The `generate_cut_array` function is used to generate the cut array that we will use to select the events that we want to analyze. The `get_units` function is used to get the units of the variables stored in the dictionary.

* * *

_class_ ana\_functions.insert\_variable(_my\_runs_, _var_, _key_, _debug\=False_)[\[source\]](_modules/ana_functions.html#insert_variable)[#](#ana_functions.insert_variable "Permalink to this definition")

Insert values for each type of signal.

_class_ ana\_functions.generate\_cut\_array(_my\_runs_, _debug\=False_)[\[source\]](_modules/ana_functions.html#generate_cut_array)[#](#ana_functions.generate_cut_array "Permalink to this definition")

This function generates an array of bool = True with length = NEvts. If cuts are applied and then you run this function, it resets the cuts.

_class_ ana\_functions.get\_units(_my\_runs_, _debug\=False_)[\[source\]](_modules/ana_functions.html#get_units)[#](#ana_functions.get_units "Permalink to this definition")

Computes and store in a dictionary the units of each variable.

* * *

**Computing peak/pedestal variables:**

These functions are used to compute the peak and pedestal varibales of the raw waveforms.

* * *

_class_ ana\_functions.compute\_peak\_variables(_my\_runs_, _key\='ADC'_, _label\=''_, _debug\=False_)[\[source\]](_modules/ana_functions.html#compute_peak_variables)[#](#ana_functions.compute_peak_variables "Permalink to this definition")

Computes the peaktime and amplitude of a collection of a run’s collection in standard format

_class_ ana\_functions.compute\_pedestal\_variables(_my\_runs_, _key\='ADC'_, _label\=''_, _buffer\=200_, _debug\=False_)[\[source\]](_modules/ana_functions.html#compute_pedestal_variables)[#](#ana_functions.compute_pedestal_variables "Permalink to this definition")

Computes the pedestal variables of a collection of a run’s collection in standard format

_class_ ana\_functions.compute\_pedestal\_variables\_sliding\_window(_my\_runs_, _key\='ADC'_, _label\=''_, _ped\_lim\=400_, _sliding\=50_, _pretrigger\=800_, _start\=0_, _debug\=False_)[\[source\]](_modules/ana_functions.html#compute_pedestal_variables_sliding_window)[#](#ana_functions.compute_pedestal_variables_sliding_window "Permalink to this definition")

Computes the pedestal variables of a collection of a run’s collection in several windows.

\*\* VARIABLES:\*\*

*   label: string added to the new variables. Eg: label = Raw, variable = PedSTD –> RawPedSTD
    
*   ped\_lim: size in bins of the sliding window
    
*   sliding: bins moved between shifts of the window
    
*   pretrigger: amount of bins to study. Eg: ped\_lim = 400, sliding = 50, pretrigger = 800 –> 8 windows to compute
    
*   start: the bin where starts the window. This way you can check the end of the window
    

_class_ ana\_functions.compute\_pedestal\_sliding\_windows(_ADC_, _ped\_lim\=400_, _sliding\=50_, _pretrigger\=800_, _start\=0_)[\[source\]](_modules/ana_functions.html#compute_pedestal_sliding_windows)[#](#ana_functions.compute_pedestal_sliding_windows "Permalink to this definition")

Taking the best between different windows in pretrigger. Same variables than “compute\_pedestal\_variables\_sliding\_window”. It checks for the best window.

* * *

We can also compute the processed waveforms with the pedestal subtracted as well as computing the power spectrum of the waveforms.

* * *

_class_ ana\_functions.compute\_ana\_wvfs(_my\_runs_, _debug\=False_)[\[source\]](_modules/ana_functions.html#compute_ana_wvfs)[#](#ana_functions.compute_ana_wvfs "Permalink to this definition")

Computes the peaktime and amplitude of a collection of a run’s collection in standard format

_class_ ana\_functions.compute\_power\_spec(_ADC_, _timebin_, _debug\=False_)[\[source\]](_modules/ana_functions.html#compute_power_spec)[#](#ana_functions.compute_power_spec "Permalink to this definition")

Computes the power spectrum of the given events. It returns both axis.

* * *

Finally, we are trying to optimize the functions by introducing `numba` libraries. The `shift_ADCs` function is used to shift the ADCs of the waveforms to the pedestal value. The `shift4_numba` function is used to shift the ADCs of the waveforms to the pedestal value using `numba` library.

wvf\_functions [#](#wvf-functions "Permalink to this heading")
--------------------------------------------------------------

These are more specific functions for analysing the waveforms.

**Average Waveforms:**

* * *

_class_ wvf\_functions.average\_wvfs(_my\_runs_, _centering\='NONE'_, _key\='ADC'_, _threshold\=0_, _cut\_label\=''_, _OPT\={}_)[\[source\]](_modules/wvf_functions.html#average_wvfs)[#](#wvf_functions.average_wvfs "Permalink to this definition")

It calculates the average waveform of a run. Select centering:

*   “NONE” -> AveWvf: each event is added without centering.
    
*   “PEAK” -> AveWvfPeak: each event is centered according to wvf argmax.
    
*   “THRESHOLD” -> AveWvfThreshold: each event is centered according to first wvf entry exceding a threshold.
    

_class_ wvf\_functions.expo\_average(_my\_run_, _alpha_)[\[source\]](_modules/wvf_functions.html#expo_average)[#](#wvf_functions.expo_average "Permalink to this definition")

This function calculates the exponential average with a given alpha. **returns**: average\[i+1\] = (1-alpha) \* average\[i\] + alpha \* my\_run\[i+1\]

_class_ wvf\_functions.unweighted\_average(_my\_run_)[\[source\]](_modules/wvf_functions.html#unweighted_average)[#](#wvf_functions.unweighted_average "Permalink to this definition")

This function calculates the unweighted average. **returns**: average\[i+1\] = (my\_run\[i\] + my\_run\[i+1\] + my\_run\[i+2\]) / 3

_class_ wvf\_functions.smooth(_my\_run_, _alpha_)[\[source\]](_modules/wvf_functions.html#smooth)[#](#wvf_functions.smooth "Permalink to this definition")

This function calculates the exponential average and then the unweighted average. **returns**: average\[i+1\] = (my\_run\[i\] + my\_run\[i+1\] + my\_run\[i+2\]) / 3 with my\_run = (1-alpha) \* average\[i\] + alpha \* my\_run\[i+1\]

* * *

**Integration:**

* * *

_class_ wvf\_functions.find\_baseline\_cuts(_raw_)[\[source\]](_modules/wvf_functions.html#find_baseline_cuts)[#](#wvf_functions.find_baseline_cuts "Permalink to this definition")

It finds the cuts with the x-axis. It returns the index of both bins.

**VARIABLES:**

*   raw: the .root that you want to analize.
    

_class_ wvf\_functions.find\_amp\_decrease(_raw_, _thrld_)[\[source\]](_modules/wvf_functions.html#find_amp_decrease)[#](#wvf_functions.find_amp_decrease "Permalink to this definition")

It finds bin where the amp has fallen above a certain threshold relative to the main peak. It returns the index of both bins.

**VARIABLES:**

*   raw: the np array that you want to analize.
    
*   thrld: the relative amp that you want to analize.
    

_class_ wvf\_functions.integrate\_wvfs(_my\_runs_, _info\={}_, _key\=''_, _cut\_label\=''_)[\[source\]](_modules/wvf_functions.html#integrate_wvfs)[#](#wvf_functions.integrate_wvfs "Permalink to this definition")

This function integrates each event waveform. There are several ways to do it and we choose it with the argument “types”.

**VARIABLES:**

*   my\_runs: run(s) we want to use
    
*   info: input information from .txt with DAQ characteristics and Charge Information.
    
*   key: waveform we want to integrate (by default any ADC)
    

In txt Charge Info part we can indicate the type of integration, the reference average waveform and the ranges we want to integrate. If I\_RANGE == -1 it fixes t0 to pedestal time and it integrates the time indicated in F\_RANGE, e.g. I\_RANGE = -1 F\_RANGE = 6e-6 it integrates 6 microsecs from pedestal time. If I\_RANGE != -1 it integrates from the indicated time to the F\_RANGE value, e.g. I\_RANGE = 2.1e-6 F\_RANGE = 4.3e-6 it integrates in that range. I\_RANGE must have same length than F\_RANGE!

* * *

vis\_functions [#](#vis-functions "Permalink to this heading")
--------------------------------------------------------------

These functions are used to visualize the data.

**Individual Events and Waveforms:**

* * *

_class_ vis\_functions.vis\_npy(_my\_run_, _keys_, _evt\_sel\=\-1_, _same\_plot\=False_, _OPT\={}_, _debug\=False_)[\[source\]](_modules/vis_functions.html#vis_npy)[#](#vis_functions.vis_npy "Permalink to this definition")

This function is a event visualizer. It plots individual events of a run, indicating the pedestal level, pedestal std and the pedestal calc limit. We can interact with the plot and pass through the events freely (go back, jump to a specific event…)

**VARIABLES:**

*   my\_run: run(s) we want to check
    
*   KEYS: choose between ADC or AnaADC to see raw (as get from ADC) or Analyzed events (starting in 0 counts), respectively. Type: List
    
*   OPT: several options that can be True or False. Type: List (a) MICRO\_SEC: if True we multiply Sampling by 1e6 (b) NORM: True if we want normalized waveforms (c) LOGY: True if we want logarithmic y-axis (d) SHOW\_AVE: if computed and True, it will show average (e) SHOW\_PARAM: True if we want to check calculated parameters (pedestal, amplitude, charge…) (f) CHARGE\_KEY: if computed and True, it will show the parametre value (g) PEAK\_FINDER: True if we want to check how many peaks are
    
*   evt\_sel: choose the events we want to see. If -1 all events are displayed, if 0 only uncutted events are displayed, if 1 only cutted events are displayed
    
*   same\_plot: True if we want to plot different channels in the SAME plot
    

_class_ vis\_functions.vis\_compare\_wvf(_my\_run_, _keys_, _compare\='RUNS'_, _OPT\={}_)[\[source\]](_modules/vis_functions.html#vis_compare_wvf)[#](#vis_functions.vis_compare_wvf "Permalink to this definition")

This function is a waveform visualizer. It plots the selected waveform with the key and allow comparisson between runs/channels.

**VARIABLES:**

*   my\_run: run(s) we want to check
    
*   KEYS: waveform to plot (AveWvf, AveWvdSPE, …). Type: List
    
*   OPT: several options that can be True or False. Type: List (a) MICRO\_SEC: if True we multiply Sampling by 1e6 (b) NORM: True if we want normalized waveforms (c) LOGY: True if we want logarithmic y-axis
    
*   compare: (a) “RUNS” to get a plot for each channel and the selected runs. Type: String (b) “CHANNELS” to get a plot for each run and the selected channels. Type: String
    

* * *

**Histograms:**

* * *

_class_ vis\_functions.vis\_var\_hist(_my\_run_, _key_, _compare\='NONE'_, _percentile\=\[0.1, 99.9\]_, _OPT\={'SHOW': True}_, _select\_range\=False_)[\[source\]](_modules/vis_functions.html#vis_var_hist)[#](#vis_functions.vis_var_hist "Permalink to this definition")

This function takes the specified variables and makes histograms. The binning is fix to 600, so maybe it is not the appropriate. Outliers are taken into account with the percentile. It discards values below and above the indicated percetiles. It returns values of counts, bins and bars from the histogram to be used in other function.

**VARIABLES:**

*   my\_run: run(s) we want to check
    
*   keys: variables we want to plot as histograms. Type: List (a) PeakAmp: histogram of max amplitudes of all events. The binning is 1 ADC. There are not outliers. (b) PeakTime: histogram of times of the max amplitude in events. The binning is the double of the sampling. There are not outliers. (c) Other variable: any other variable. Here we reject outliers.
    
*   percentile: percentile used for outliers removal
    

WARNING! Maybe the binning stuff should be studied in more detail.

_class_ vis\_functions.vis\_two\_var\_hist(_my\_run_, _keys_, _compare\='NONE'_, _percentile\=\[0.1, 99.9\]_, _select\_range\=False_, _OPT\={}_)[\[source\]](_modules/vis_functions.html#vis_two_var_hist)[#](#vis_functions.vis_two_var_hist "Permalink to this definition")

This function plots two variables in a 2D histogram. Outliers are taken into account with the percentile. It plots values below and above the indicated percetiles, but values are not removed from data.

**VARIABLES:**

*   my\_run: run(s) we want to check
    
*   keys: variables we want to plot as histograms. Type: List
    
*   percentile: percentile used for outliers removal
    
*   select\_range: if we still have many outliers we can select the ranges in x and y axis.
    

* * *

dec\_functions [#](#dec-functions "Permalink to this heading")
--------------------------------------------------------------

_class_ dec\_functions.generate\_SER(_my\_runs_, _dec\_runs_, _SPE\_runs_, _scaling\_type\='Amplitude'_)[\[source\]](_modules/dec_functions.html#generate_SER)[#](#dec_functions.generate_SER "Permalink to this definition")

This function rescales AveWvfs from light runs to SPE level to be used for wvf deconvolution:

**VARIABLES:**

*   my\_runs: DICTIONARY containing the wvf to be deconvolved.
    
*   dec\_runs: DICTIONARY containing the wvfs that work as detector response (light runs).
    
*   SPE\_runs: DICTIONARY containing the SPE wvf that serve as reference to rescale dec\_runs.
    

_class_ dec\_functions.deconvolve(_my\_runs_, _keys\=\[\]_, _noise\_run\=\[\]_, _peak\_buffer\=20_, _OPT\={}_)[\[source\]](_modules/dec_functions.html#deconvolve)[#](#dec_functions.deconvolve "Permalink to this definition")

This function deconvolves any given number of arrays according to a provided SPE template. By default it uses a gaussian filter fitted to a wiener assuming gaussian noise at 0.5 amp. SPE level.

**VARIABLES:**

*   my\_runs: DICTIONARY containing the wvf to be deconvolved.
    
*   keys: LIST containing the keys of \[wvf, template, outputkey\].
    
*   peak\_buffer: INT with left distance from peak to calculate baseline.
    
*   OPT: DICTIONARY with settings and vis options (“SHOW”, “LOGY”, “NORM”, “FILTER”: Gauss/Wiener, etc.).
    

_class_ dec\_functions.convolve(_my\_runs_, _keys\=\[\]_, _OPT\={}_)[\[source\]](_modules/dec_functions.html#convolve)[#](#dec_functions.convolve "Permalink to this definition")

_class_ dec\_functions.check\_array\_len(_wvf1_, _wvf2_)[\[source\]](_modules/dec_functions.html#check_array_len)[#](#dec_functions.check_array_len "Permalink to this definition")

_class_ dec\_functions.check\_array\_even(_wvf_)[\[source\]](_modules/dec_functions.html#check_array_even)[#](#dec_functions.check_array_even "Permalink to this definition")

_class_ dec\_functions.conv\_func2(_wvf_, _t0_, _sigma_, _tau1_, _a1_, _tau2_, _a2_)[\[source\]](_modules/dec_functions.html#conv_func2)[#](#dec_functions.conv_func2 "Permalink to this definition")

_class_ dec\_functions.gauss(_f_, _fc_, _n_)[\[source\]](_modules/dec_functions.html#gauss)[#](#dec_functions.gauss "Permalink to this definition")

_class_ dec\_functions.fit\_gauss(_f_, _fc_, _n_)[\[source\]](_modules/dec_functions.html#fit_gauss)[#](#dec_functions.fit_gauss "Permalink to this definition")

fit\_functions [#](#fit-functions "Permalink to this heading")
--------------------------------------------------------------

_class_ fit\_functions.chi\_squared(_x_, _y_, _popt_)[\[source\]](_modules/fit_functions.html#chi_squared)[#](#fit_functions.chi_squared "Permalink to this definition")

_class_ fit\_functions.pure\_scint(_time_, _t0_, _a1_, _a2_, _tau1_, _tau2_)[\[source\]](_modules/fit_functions.html#pure_scint)[#](#fit_functions.pure_scint "Permalink to this definition")

_class_ fit\_functions.gauss(_x_, _a_, _x0_, _sigma_)[\[source\]](_modules/fit_functions.html#gauss)[#](#fit_functions.gauss "Permalink to this definition")

_class_ fit\_functions.gaussian\_train(_x_, _\*params_)[\[source\]](_modules/fit_functions.html#gaussian_train)[#](#fit_functions.gaussian_train "Permalink to this definition")

_class_ fit\_functions.loggaussian\_train(_x_, _\*params_)[\[source\]](_modules/fit_functions.html#loggaussian_train)[#](#fit_functions.loggaussian_train "Permalink to this definition")

_class_ fit\_functions.gaussian(_x_, _height_, _center_, _width_)[\[source\]](_modules/fit_functions.html#gaussian)[#](#fit_functions.gaussian "Permalink to this definition")

_class_ fit\_functions.pmt\_spe(_x_, _height_, _center_, _width_)[\[source\]](_modules/fit_functions.html#pmt_spe)[#](#fit_functions.pmt_spe "Permalink to this definition")

_class_ fit\_functions.loggaussian(_x_, _height_, _center_, _width_)[\[source\]](_modules/fit_functions.html#loggaussian)[#](#fit_functions.loggaussian "Permalink to this definition")

_class_ fit\_functions.func(_t_, _t0_, _sigma_, _a_, _tau_)[\[source\]](_modules/fit_functions.html#func)[#](#fit_functions.func "Permalink to this definition")

_class_ fit\_functions.func2(_t_, _p_, _t0_, _sigma_, _a1_, _tau1_, _sigma2_, _a2_, _tau2_)[\[source\]](_modules/fit_functions.html#func2)[#](#fit_functions.func2 "Permalink to this definition")

_class_ fit\_functions.logfunc2(_t_, _p_, _t0_, _sigma1_, _a1_, _tau1_, _sigma2_, _a2_, _tau2_)[\[source\]](_modules/fit_functions.html#logfunc2)[#](#fit_functions.logfunc2 "Permalink to this definition")

_class_ fit\_functions.logfunc3(_t_, _p_, _t0_, _sigma_, _a1_, _tau1_, _a2_, _tau2_, _a3_, _tau3_)[\[source\]](_modules/fit_functions.html#logfunc3)[#](#fit_functions.logfunc3 "Permalink to this definition")

_class_ fit\_functions.func3(_t_, _p_, _t0_, _sigma_, _a1_, _tau1_, _a2_, _tau2_, _a3_, _tau3_)[\[source\]](_modules/fit_functions.html#func3)[#](#fit_functions.func3 "Permalink to this definition")

_class_ fit\_functions.scfunc(_t_, _a_, _b_, _c_, _d_, _e_, _f_)[\[source\]](_modules/fit_functions.html#scfunc)[#](#fit_functions.scfunc "Permalink to this definition")

_class_ fit\_functions.gaussian\_fit(_counts_, _bins_, _bars_, _thresh_, _fit\_function\='gaussian'_, _custom\_fit\=\[0\]_)[\[source\]](_modules/fit_functions.html#gaussian_fit)[#](#fit_functions.gaussian_fit "Permalink to this definition")

This function fits the histogram, to a gaussians, which has been previoulsy visualized with: **counts, bins, bars = vis\_var\_hist(my\_runs, run, ch, key, OPT=OPT)** And return the parameters of the fit (if performed)

_class_ fit\_functions.gaussian\_train\_fit(_counts_, _bins_, _bars_, _thresh_, _fit\_function\='gaussian'_)[\[source\]](_modules/fit_functions.html#gaussian_train_fit)[#](#fit_functions.gaussian_train_fit "Permalink to this definition")

This function fits the histogram, to a train of gaussians, which has been previoulsy visualized with: **counts, bins, bars = vis\_var\_hist(my\_runs, run, ch, key, OPT=OPT)** And return the parameters of the fit (if performed)

_class_ fit\_functions.pmt\_spe\_fit(_counts_, _bins_, _bars_, _thresh_)[\[source\]](_modules/fit_functions.html#pmt_spe_fit)[#](#fit_functions.pmt_spe_fit "Permalink to this definition")

This function fits the histogram, to a train of gaussians, which has been previoulsy visualized with: **counts, bins, bars = vis\_var\_hist(my\_runs, run, ch, key, OPT=OPT)** And return the parameters of the fit (if performed) \[es muy parecida a gaussian\_train\_fit; hay algunas cosas que las coge en log pero igual se pueden unificar\] \[se le puede dedicar un poco mas de tiempo para tener un ajuste mas fino pero parece que funciona\]

_class_ fit\_functions.peak\_fit(_fit\_raw_, _raw\_x_, _buffer_, _thrld_, _sigma\_fast\=1e-09_, _a\_fast\=1_, _tau\_fast\=1e-08_, _OPT\={}_)[\[source\]](_modules/fit_functions.html#peak_fit)[#](#fit_functions.peak_fit "Permalink to this definition")

This function fits the peak to a gaussian function, and returns the parameters

_class_ fit\_functions.sipm\_fit(_raw_, _raw\_x_, _fit\_range_, _thrld\=1e-06_, _OPT\={}_)[\[source\]](_modules/fit_functions.html#sipm_fit)[#](#fit_functions.sipm_fit "Permalink to this definition")

DOC

_class_ fit\_functions.scint\_fit(_raw_, _raw\_x_, _fit\_range_, _thrld\=1e-06_, _i\_param\={}_, _OPT\={}_)[\[source\]](_modules/fit_functions.html#scint_fit)[#](#fit_functions.scint_fit "Permalink to this definition")

DOC

_class_ fit\_functions.sc\_fit(_raw_, _raw\_x_, _fit\_range_, _thrld\=1e-06_, _OPT\={}_)[\[source\]](_modules/fit_functions.html#sc_fit)[#](#fit_functions.sc_fit "Permalink to this definition")

_class_ fit\_functions.fit\_wvfs(_my\_runs_, _signal\_type_, _thrld_, _fit\_range\=\[0, 200\]_, _i\_param\={}_, _in\_key\=\['ADC'\]_, _out\_key\=''_, _OPT\={}_)[\[source\]](_modules/fit_functions.html#fit_wvfs)[#](#fit_functions.fit_wvfs "Permalink to this definition")

DOC

_class_ fit\_functions.get\_initial\_parameters(_i\_param_)[\[source\]](_modules/fit_functions.html#get_initial_parameters)[#](#fit_functions.get_initial_parameters "Permalink to this definition")

DOC

[

Previous

**Introduction**



](Intro.html)

Copyright © 2023, Rodrigo Alvárez-Garrote, Andrés de la Torre Rojo, Sergio Manthey Corchado, Laura Pérez-Molina

Made with [Sphinx](https://www.sphinx-doc.org/) and [@pradyunsg](https://pradyunsg.me)'s [Furo](https://github.com/pradyunsg/furo)

On this page

*   [**Look inside the libraries**](#)
    *   [io\_functions](#io-functions)
        *   [`color_list`](#io_functions.color_list)
        *   [`print_colored`](#io_functions.print_colored)
        *   [`read_input_file`](#io_functions.read_input_file)
        *   [`list_to_string`](#io_functions.list_to_string)
        *   [`generate_input_file`](#io_functions.generate_input_file)
        *   [`write_output_file`](#io_functions.write_output_file)
        *   [`binary2npy`](#io_functions.binary2npy)
        *   [`root2npy`](#io_functions.root2npy)
        *   [`check_key`](#io_functions.check_key)
        *   [`print_keys`](#io_functions.print_keys)
        *   [`delete_keys`](#io_functions.delete_keys)
        *   [`get_preset_list`](#io_functions.get_preset_list)
        *   [`load_npy`](#io_functions.load_npy)
        *   [`save_proccesed_variables`](#io_functions.save_proccesed_variables)
    *   [ana\_functions](#ana-functions)
        *   [`insert_variable`](#ana_functions.insert_variable)
        *   [`generate_cut_array`](#ana_functions.generate_cut_array)
        *   [`get_units`](#ana_functions.get_units)
        *   [`compute_peak_variables`](#ana_functions.compute_peak_variables)
        *   [`compute_pedestal_variables`](#ana_functions.compute_pedestal_variables)
        *   [`compute_pedestal_variables_sliding_window`](#ana_functions.compute_pedestal_variables_sliding_window)
        *   [`compute_pedestal_sliding_windows`](#ana_functions.compute_pedestal_sliding_windows)
        *   [`compute_ana_wvfs`](#ana_functions.compute_ana_wvfs)
        *   [`compute_power_spec`](#ana_functions.compute_power_spec)
    *   [wvf\_functions](#wvf-functions)
        *   [`average_wvfs`](#wvf_functions.average_wvfs)
        *   [`expo_average`](#wvf_functions.expo_average)
        *   [`unweighted_average`](#wvf_functions.unweighted_average)
        *   [`smooth`](#wvf_functions.smooth)
        *   [`find_baseline_cuts`](#wvf_functions.find_baseline_cuts)
        *   [`find_amp_decrease`](#wvf_functions.find_amp_decrease)
        *   [`integrate_wvfs`](#wvf_functions.integrate_wvfs)
    *   [vis\_functions](#vis-functions)
        *   [`vis_npy`](#vis_functions.vis_npy)
        *   [`vis_compare_wvf`](#vis_functions.vis_compare_wvf)
        *   [`vis_var_hist`](#vis_functions.vis_var_hist)
        *   [`vis_two_var_hist`](#vis_functions.vis_two_var_hist)
    *   [dec\_functions](#dec-functions)
        *   [`generate_SER`](#dec_functions.generate_SER)
        *   [`deconvolve`](#dec_functions.deconvolve)
        *   [`convolve`](#dec_functions.convolve)
        *   [`check_array_len`](#dec_functions.check_array_len)
        *   [`check_array_even`](#dec_functions.check_array_even)
        *   [`conv_func2`](#dec_functions.conv_func2)
        *   [`gauss`](#dec_functions.gauss)
        *   [`fit_gauss`](#dec_functions.fit_gauss)
    *   [fit\_functions](#fit-functions)
        *   [`chi_squared`](#fit_functions.chi_squared)
        *   [`pure_scint`](#fit_functions.pure_scint)
        *   [`gauss`](#fit_functions.gauss)
        *   [`gaussian_train`](#fit_functions.gaussian_train)
        *   [`loggaussian_train`](#fit_functions.loggaussian_train)
        *   [`gaussian`](#fit_functions.gaussian)
        *   [`pmt_spe`](#fit_functions.pmt_spe)
        *   [`loggaussian`](#fit_functions.loggaussian)
        *   [`func`](#fit_functions.func)
        *   [`func2`](#fit_functions.func2)
        *   [`logfunc2`](#fit_functions.logfunc2)
        *   [`logfunc3`](#fit_functions.logfunc3)
        *   [`func3`](#fit_functions.func3)
        *   [`scfunc`](#fit_functions.scfunc)
        *   [`gaussian_fit`](#fit_functions.gaussian_fit)
        *   [`gaussian_train_fit`](#fit_functions.gaussian_train_fit)
        *   [`pmt_spe_fit`](#fit_functions.pmt_spe_fit)
        *   [`peak_fit`](#fit_functions.peak_fit)
        *   [`sipm_fit`](#fit_functions.sipm_fit)
        *   [`scint_fit`](#fit_functions.scint_fit)
        *   [`sc_fit`](#fit_functions.sc_fit)
        *   [`fit_wvfs`](#fit_functions.fit_wvfs)
        *   [`get_initial_parameters`](#fit_functions.get_initial_parameters)