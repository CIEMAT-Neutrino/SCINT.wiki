Welcome to the CYTHON_TOOLS wiki!
<!---
![minions](https://user-images.githubusercontent.com/80100549/216773692-cf8e4b42-eae5-4153-9401-3941ee046770.png)
-->
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢸⡿⠃⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢠⠴⠚⠛⠓⠶⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⣤⣄⣀⠀⠀⢀⣀⠀⠀⠀⠀⠀⠀⠀⡀⠀⠀⠀⠀⢀⣠⣴⡶⣆⠀⠀⠀⠀⠀⣠⣴⣶⣿⣦⣄⠀⠀⠀⠈⢧⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⡀⠀⠀⠀⠀⠀⠀
⠀⠀⠻⣿⡏⠀⡞⣩⣍⡽⠤⢤⡿⣧⡀⢸⣿⣾⠃⠀⣰⣿⠿⠃⣰⣿⣷⠴⠤⣄⡀⣿⣥⣿⡉⣿⣿⡿⠶⢶⣦⣾⠀⠀⠀⠀⠀⠀⠀⠀⢰⡿⠋⠉⣫⡽⢿⣶⠦⣀⠀
⠀⠀⠀⢹⡇⠈⠳⣿⡏⢴⣢⣾⣇⠀⢻⣄⠈⢿⡆⠀⠙⢷⣶⣿⣿⣿⣿⣦⡀⠀⠹⡎⠙⡟⠻⠛⠉⠀⠀⠀⠀⡇⠐⣷⣶⡆⠀⠀⠀⠀⠻⣧⣴⣞⠋⠁⣠⣿⡄⠈⡇
⠀⠀⠀⡴⢿⡦⣄⠀⠙⠿⠿⠻⣿⣆⠀⠙⣦⠈⢿⡄⠀⠈⠛⠉⠉⠁⠈⠙⢿⣦⡀⢹⢸⠀⠀⠀⠀⠀⠀⠀⠀⡇⠀⠙⠛⢿⣦⡀⢀⣔⣀⣀⣀⠈⠛⠿⠟⠛⢿⣦⠁
⠀⢀⣾⣷⣽⠿⠿⠇⠀⠀⠀⠀⠈⠻⣷⡀⠈⣇⣸⢻⣿⣿⡦⠀⠀⠀⠀⠀⠀⠹⣷⣀⡎⠠⠤⠤⠖⠛⠀⠀⢀⡇⠀⠀⠀⠀⠙⢻⠏⠘⣷⣶⣯⣽⡦⠀⠀⠀⠀⣻⠇
⠀⣼⣷⣿⣿⣿⣦⣄⡀⠀⠀⠀⠀⠀⠘⢿⣄⣹⣿⣆⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⠟⢸⣀⡀⠀⠀⠀⠀⣀⣠⣾⠀⠀⠀⠀⠀⠀⠘⣧⠀⠈⠉⠙⠋⠁⠀⠀⣀⡴⠋⠀
⢰⡟⢻⣿⣧⣾⣿⠋⠙⠛⠳⢶⣤⣀⠀⢈⣿⣿⣷⣮⣹⣿⡶⠖⠛⠛⠛⠳⣾⡅⠀⣼⢻⣿⣿⣿⡿⠛⠉⠉⣘⣧⣄⠀⠀⠀⠀⣸⠝⣳⣶⣤⣤⣴⡿⠿⠛⢿⡁⠀⠀
⢸⣷⣾⡟⢻⣿⣇⠀⠀⠀⠀⠀⠈⠛⢿⠋⢹⣿⣯⣿⣿⣿⡁⠀⠀⠀⢠⣞⣥⡇⢰⣿⣿⣿⣿⠻⣧⣤⣀⣠⡏⠉⢛⣇⠀⠀⢸⣿⣾⣿⣿⣯⣿⡇⠀⠀⣴⣿⣿⡇⠀
⣈⠻⣏⣰⣾⡻⣿⣿⣶⣤⣄⣀⣠⠞⢹⠀⠀⠻⣿⣿⣶⣿⣿⣿⣷⣶⡿⢿⡿⠁⠈⢿⣿⣿⣿⣧⡹⣿⣿⣿⠃⠀⣹⣿⡀⠀⠘⢿⣿⣿⣿⣿⣿⣷⣶⣶⡿⠛⠋⠁⠀
⠻⢿⣿⡿⠛⠛⠛⢻⣿⣿⡿⠛⢻⣿⡿⠀⢲⣾⣿⣿⠋⠉⣿⣿⡟⠉⠀⠀⠀⠀⠸⢿⣿⣿⠁⠙⣿⣿⠉⠁⠀⠀⠙⠿⠃⠘⢷⣾⣿⡿⠉⠉⠙⢿⣿⡏⠀⠀⠀⠀⠀
⠀⠀⠈⠀⠀⠀⠀⠉⠉⠉⠁⠀⠈⠉⠁⠀⠀⠈⠉⠋⠀⠀⠈⠉⠁⠀⠀⠀⠀⠀⠀⠀⠈⠁⠀⠀⠉⠉⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠉⠀⠀⠀⠀⠈⠉⠀

$\Large{\textbf{CYTHON TOOLS}}$

$\large{\textbf{R. Alvarez, A. de la Torre, L. Perez, S. Manthey}} $

***
### Table of Contents

* [Introduction](#introduction)
* [Getting Started - Setup](#setup)
* [How to RUN](#run)
    * [Linux](#linux)
    * [Windows](#windows)
    * [MacOS](#macos)
* [Look inside MACROS](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-MACROS)
    * [00Raw2Np.py](#raw)
    * [01PreProcess.py](#pre-process)
    * [02Processs.py](#process)
    * [03Calibration.py](#calibration)
    * [04Scintillation.py](#scintillation)
    * [05Deconvolution.py](#deconvolution)
    * [0XVisEvent.py](#visevent)
* [Look inside LIB](#lib)
    * [io_functions.py](#io)
    * [ana_functions.py](#ana)
    * [wvf_functions.py](#wvf)
    * [cal_functions.py](#cal)
    * [vis_functions.py](#vis)
    * [dec_functions.py](#dec)
    * [fit_functions.py](#fit)

***
# Introduction <a ID="introduction"></a>
This is a python library to process and analyze raw data from the **IR02 laboratory**.

We want:

* Classless structure, dictionaries hold all the run/ch information + the waveforms.   
*  To avoid as much overcalculation as possible, in particular:
    * Calculate pedestal/charge/time values all at once and store them separately from the raw data
    * Prevent excessive memory usage when dealing with multiple runs.

We $\textcolor{red}{DON'T}$ want:

* Complicated hierarchies
* Commented/uncommented lines with the same code but different runs/configs

The idea is that all the functions used are compatible between them and moreover, that the obtained output is suitable to be used with all the functions. The objectives of the library are scheduled as follow:

**OBJECTIVES**

1. Study the  detector
    * GAIN → Calibration → {CUTS + GAUSSIAN FITS}
    * Data analysis (RAW processing)
    * Characterization → Effective fits, X-talk…
2. Physics studies
    * Signal deconvolution
    * Physics fits
    * MC simulations
3. Electronics studies

</p>

![workflow](https://user-images.githubusercontent.com/80100549/217308694-5d3eafe9-2555-4381-874c-226137d56ced.png)


***


# Getting started - Setup <a ID="setup"></a>

Download the library by cloning it from GitHub with:

```bash
   git clone https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS.git 
```

The library is arranged in the folders you see in the following image:

![clone](https://user-images.githubusercontent.com/80100549/216777145-573e716c-70ac-41c7-9bd1-a8873778e4d8.png)


$\verb+\input+$ → input txt files are stored here and they are used as input in all the macros

$\verb+\lib+$ → libraries where all the functions are stored (see #lib section for more details)

$\verb+\macros+$ → macros we will run to analyse the data (see #macros section for more details)

$\verb+\notebooks+$ → some useful notebooks for interactive visualization

Second step is installing all the packages needed for the library to run. This is prepared in the $\verb+scripts+$ folder </p>

```bash
   cd scripts
   ./setup.sh
```

Which will install all the dependencies added as requirements in $\verb+requirements.txt+$ and $\verb+requirementsTeX.txt+$

images installation

> :heavy_check_mark: $\textcolor{lightgreen}{SUCCESS}$ 
> Everything is working well.

Now you will have two new folders $\verb+\data+$ where we will store the raw and processed data and $\verb+\fit_data+$ where we will store txt files with results for the fits we perform.

The next step will be copy the raw data to start working with it. You can configure this in the $\verb+\copy_data.sh+$ script. 

```bash
   ./copy_data.sh
```

By default it is configured to copy one run of each type of Feb22_2 campaign (our reference campagin) but later on you can change it! The copied data (from pnfs) are stored in $\verb+\/data/Feb22_2/raw.sh+$


> :bulb: $\textcolor{white}{Tip:}$
>
> Now you can check the last script to get ideas on how the CYTHON TOOLs library works (```sh MergeDebug.sh```) However this is explained in more detail in the following sections.


> :information_source: $\textcolor{lightblue}{Info}$
>
> Ideally we want to work in $\verb+/pnfs/ciemat.es/data/neutrinos/FOLDER+$ and so we mount the folder in our computer with:     

```bash
   sshfs USER@pcaeXYZ.ciemat.es:/pnfs/ciemat.es/data/neutrinos/FOLDER ../data
```
:warning: Making sure empty data folder exists :warning: (you will need to change the default configuration built with the setup script)

Once this is done we will find in the following distribution:                                                          

$\verb+data/MONTH/raw/runXX+$      with the waveY.dat files and                                                               

$\verb+data/MONTH/npy/runXX_chYY+$ with npz created. (npz_names=keys of the my_runs dict in the macros' workflow) 


***
# How to RUN <a ID="run"></a>

To perform the analysis we will run the different macros. All of them need as input a txt file where we include the information of the runs we are analysing. In the $\verb+/input+$ folder you will find examples of txt files where we choose the runs/ch.


:fast_forward: $\textcolor{orange}{Example}$ $\verb+MergeDebug.txt+$

```raw
   # Do not use spaces " " except between KEYWORD and input variables
   # If input variables are a list, use "," as a separator

   RAW_DATA: DAT
   MONTH: Feb22_2

   SAMPLING: 4e-9

   OV_LABEL: OV1

   MUONS_RUNS: 29
   LIGHT_RUNS: 9
   ALPHA_RUNS: 25
   CALIB_RUNS: 1

   CHAN_LABEL: SiPM0,SC
   CHAN_STNRD: 0,6
   CHAN_CALIB: 0,6
   CHAN_POLAR: -1,1
```

This input file could be introduced as a terminal argument when we run the macros otherwise it will be asked as an input afterwards.


## Linux <a ID="linux"></a>

```bash
   cd ../macros
   python3 macro.py InputFile
```

## Windows <a ID="windows"></a>


## MacOS <a ID="macos"></a>


***
# Look inside MACROS <a ID="macros"></a>



## 00Raw2Np <a ID="raw"></a>


Converts the $\verb+.dat+$ files from $\verb+/data/MONTH/raw+$ into $\verb+.npz+$ files at $\verb+/data/MONTH/npy+$ 


```python
try:
    input_file = sys.argv[1]
except IndexError:
    input_file = input("Please select input File: ")

info = read_input_file(input_file)

runs = []; channels = []
runs = np.append(runs,info["CALIB_RUNS"])
# runs = np.append(runs,info["LIGHT_RUNS"])
# runs = np.append(runs,info["ALPHA_RUNS"])
# runs = np.append(runs,info["MUONS_RUNS"])

channels = np.append(channels,info["CHAN_STNRD"])

# From the input txt file you can choose the extension of your input file

# NEEDS UPDATE!
# if info["RAW_DATA"][0] == "ROOT":
#     print("----- Taking a .root file as input data -----")
#     root2npy(runs.astype(int),channels.astype(int),info=info)

if info["RAW_DATA"][0] == "DAT":
    print("----- Taking a .dat file as input data -----")
    binary2npy(runs.astype(int),channels.astype(int),info=info,compressed=True,force=False)
```

:fast_forward: $\textcolor{orange}{RUN}$ (in `macros` folder)
```bash
   python3 00Raw2Np.py
```

> :heavy_check_mark: 
>
>If everything is OK you should get new folders $\verb+/data/Feb22_2/npy/runXX_chYY+$ and see a display in the terminal similar to:

![output_raw2np](https://user-images.githubusercontent.com/80100549/216779958-6dd38b8e-23bb-41c3-8eb8-0283ff6d8a63.png)


(the same structure is implemented for all the macros)

where we see the destination file and if the different files existed previously, are overwritten etc...


## 01PreProcess <a ID="pre-process"></a>

This macro will process the {RawPedestal, RawPeak} variables for the RawADC that are computed and saved in .npz files. You will see as terminal output the saved files. By default the saving is set to force = True and so if you pre-process files that already existed they will be overwritten. 


```python
try:
    input_file = sys.argv[1]
except IndexError:
    input_file = input("Please select input File: ")

info = read_input_file(input_file)
runs = []; channels = []
runs = np.append(runs,info["CALIB_RUNS"])
# runs = np.append(runs,info["LIGHT_RUNS"])
# runs = np.append(runs,info["ALPHA_RUNS"])
# runs = np.append(runs,info["MUONS_RUNS"])

channels = np.append(channels,info["CHAN_STNRD"])

""" To-Do: Avoid using loop in this macro. Maybe "ADC" type dict can be loaded in lazy mode """

# PRE-PROCESS RAW #
for run, ch in product(runs.astype(int),channels.astype(int)):
    # Start to load_runs 
    my_runs = load_npy([run],[ch], preset="RAW", info=info, compressed=True)
    
    compute_peak_variables(my_runs,key="RawADC",label="Raw")
    compute_pedestal_variables(my_runs,key="RawADC",label="Raw")
    print_keys(my_runs)
    delete_keys(my_runs,["RawADC"]) # Delete previous peak and pedestal variables
    save_proccesed_variables(my_runs,"ALL",info=info, force=True)
```

:fast_forward: $\textcolor{orange}{RUN}$ (in `macros` folder)
```bash
   python3 01PreProcess.py MergeDebug
```

![output_pre-process](https://user-images.githubusercontent.com/80100549/216780095-32340f1e-0391-4ed2-acee-5a27560bd31a.png)



## 02Processs <a ID="process"></a>


This macro will process the {Pedestal, Peak} variables for the ADC are computed and saved in .npz files. You will see as terminal output the saved files. By default the saving is set to force = True and so if you pre-process files that already existed they will be overwritten. However, we delete the RawKeys from the my_runs dictionary to save computing time (RawInfo don’t change).


```python
try:
    input_file = sys.argv[1]
except IndexError:
    input_file = input("Please select input File: ")

info = read_input_file(input_file)
runs = []; channels = []
runs = np.append(runs,info["CALIB_RUNS"])
# runs = np.append(runs,info["LIGHT_RUNS"])
# runs = np.append(runs,info["ALPHA_RUNS"])
# runs = np.append(runs,info["MUONS_RUNS"])

channels = np.append(channels,info["CHAN_STNRD"])

""" To-Do: Avoid using loop in this macro. Maybe "ADC" type dict can be loaded in lazy mode """

# PROCESS WAVEFORMS (Run in loop to avoid memory issues)
for run, ch in product(runs.astype(int),channels.astype(int)):
    
    my_runs = load_npy([run],[ch],preset="RAW",info=info,compressed=True)
    compute_ana_wvfs(my_runs,debug=False)

    insert_variable(my_runs,np.ones(len(channels)),"PChannel") # Change polarity!
    compute_peak_variables(my_runs,key="ADC")                  # Compute new peak variables
    compute_pedestal_variables(my_runs,key="ADC",debug=False)  # Compute new ped variables
    
    print_keys(my_runs)
    average_wvfs(my_runs,centering="NONE")                     # Compute average wvfs
    # # average_wvfs(my_runs,centering="PEAK") # Compute average wvfs VERY COMPUTER INTENSIVE!
    # # average_wvfs(my_runs,centering="THRESHOLD") # Compute average wvfs EVEN MORE COMPUTER INTENSIVE!
    integrate_wvfs(my_runs,["ChargeAveRange"],"AveWvf",["DAQ", 250],[0,100]) # Compute charge according to selected average wvf ("AveWvf", "AveWvfPeak", "AveWvfThreshold")
    
    delete_keys(my_runs,["RawADC",'RawPeakAmp', 'RawPeakTime', 'RawPedSTD', 'RawPedMean', 'RawPedMax', 'RawPedMin', 'RawPedLim','RawPChannel']) # Delete branches to avoid overwritting
    save_proccesed_variables(my_runs,"ALL",info=info, force=True)
    del my_runs
```

In this macro we also compute the charge with:

$\verb+integrate_wvfs(my_runs, ["ChargeAveRange"], "AveWvf", ["DAQ", 250], [0,100])+$

It will be used for calibrating the sensors in the following macro.

:fast_forward: $\textcolor{orange}{RUN}$ (in `macros` folder)
```bash
   python3 02Process.py MergeDebug
```

![output_process](https://user-images.githubusercontent.com/80100549/216780212-01d52730-1675-42e6-ad15-472f793e7d02.png)

## 03Integration <a ID="calibration"></a>

## 04Calibration <a ID="calibration"></a>


Compute a calibration ($\verb+ChargeAveRange [pC]+$) histogram where the peaks for the PED/1PE/2PE etc are fitted to obtain the gain. 


```python
try:
    input_file = sys.argv[1]
except IndexError:
    input_file = input("Please select input File: ")

info = read_input_file(input_file)

runs = []; channels = []
runs = np.append(runs,info["CALIB_RUNS"])
channels = np.append(channels,info["CHAN_STNRD"])      

for run, ch in product(runs.astype(int),channels.astype(int)):
    my_runs = load_npy([run],[ch], branch_list=["ADC","ChargeAveRange"], info=info,compressed=True)#preset="ANA"

    print_keys(my_runs)

    int_key = ["ChargeAveRange"]
    OPT = {
        "LOGY": False,
        "PRINT_KEYS":False,
        "SHOW": True
        }

    ## Calibration ##
    print("Run ", run, "Channel ", ch)
    popt, pcov, perr = calibrate(my_runs,int_key,OPT)
    
    ## Calibration parameters = mu,height,sigma,gain,sn0,sn1,sn2 ##
    save_calibration = compute_cal_parameters(popt, pcov)
    calibration_txt(run, ch, info=info, array_parameters=save_calibration)
    
    ## SPE Average Waveform ##
    SPE_min_charge = popt[3]-popt[5]
    SPE_max_charge = popt[3]+popt[5]
    cut_min_max(my_runs, int_key, limits = {int_key[0]: [SPE_min_charge,SPE_max_charge]})
    average_wvfs(my_runs,centering="NONE",cut_label="SPE")

    save_proccesed_variables(my_runs,info=info,branch_list=["AveWvfSPE"])
```

The parameters are computed from the best fit parameters and covariance matrix obtained from the curve_fit function. These parameters are saved in a txt for each channel.

With the cuts functions we also compute the SPE waveform (that can be visualized with the Vis macros)

:fast_forward: $\textcolor{orange}{RUN}$ (in `macros` folder)
```bash
   python3 03Calibration.py MergeDebug
```

![output3_calibration](https://user-images.githubusercontent.com/80100549/216780474-e27de638-6480-4493-be7d-d862071ce3fb.png)

If everything is working as it should toy should obtain the following histograms (raw and fitted) and a txt file with the calibration parameters (if confirmed when asked through terminal)

![output1_calibration](https://user-images.githubusercontent.com/80100549/216780517-83626377-c8d2-4175-a8bd-52f335516c99.png | width=50)
![output2_calibration](https://user-images.githubusercontent.com/80100549/216780515-670d931d-8421-4d09-a590-9472c308d12a.png)
![output4_calibration](https://user-images.githubusercontent.com/80100549/216780646-c74b5aab-069f-466b-a547-d63fc52f7919.png)

:heavy_check_mark: $\textcolor{lightgreen}{OK}$ Everything is working well :)

## 05Scintillation <a ID="scintillation"></a>






## 06Deconvolution <a ID="deconvolution"></a>






## 0XVisEvent <a ID="visevent"></a>


We can visualize the individual events from the moment we pre-process the waveforms and obtain RawInfo.


```python
try:
    input_folder = sys.argv[1]
    input_runs = sys.argv[2]
    input_channels = sys.argv[3]
except IndexError:
    input_folder = input("Please select FOLDER (e.g Feb22_2): ")
    input_runs = input("Please select RUNS (separated with commas): ")
    input_channels = input("Please select CHANNELS (separated with commas): ")

runs     = [int(r) for r in input_runs.split(",")]
channels = [int(c) for c in input_channels.split(",")]

info = {"MONTH": [input_folder]}
OPT  = {
    "MICRO_SEC":   True,
    "NORM":        False,                # Runs can be displayed normalised (True/False)
    "LOGY":        False,               # Runs can be displayed in logy (True/False)
    "SHOW_AVE":    "AveWvfSPE",             # If computed, vis will show average (AveWvf,AveWvfSPE,etc.)
    "SHOW_PARAM":  True,                 # Print terminal information (True/False)
    "CHARGE_KEY":  "ChargeAveRange",     # Select charge info to be displayed. Default: "ChargeAveRange" (if computed)
    "PEAK_FINDER": False,                # Finds possible peaks in the window (True/False)
    "LEGEND":      False                 # Shows plot legend (True/False)
    }
###################################

##### LOAD RUNS #####
# my_runs = load_npy(runs,channels,preset="RAW",info=info,compressed=True)
my_runs = load_npy(runs,channels,preset="ANA",info=info,compressed=True)
print(my_runs[runs[0]][channels[0]].keys())
#####################

##### EVENT VISUALIZER #####
# vis_npy(my_runs, ["RawADC"], evt_sel = -1, same_plot = False, OPT = OPT) # Input variables should be lists of integers
vis_npy(my_runs, ["ADC"], evt_sel = -1, same_plot = False, OPT = OPT) # Input variables should be lists of integers
#####################

##### CUTS #####
cut_min_max(my_runs, ["PeakAmp"], {"PeakAmp": [18,1000]})
# cut_min_max_sim(my_runs, ["PeakAmp", "ChargeAveRange"], {"PeakAmp": [30,45], "ChargeAveRange": [1.2, 2]})
# cut_lin_rel(my_runs, ["PeakAmp", "ChargeAveRange"])
################

##### HISTOGRAMS #####
for r in runs:
    for c in channels:
        vis_var_hist(my_runs, r, c, "PeakAmp", [0.1,99.9], OPT = {"Show": True})
        # vis_var_hist(my_runs, r, c, "ChargeAveRange",[0.1,99.9], {"Show": True})
        # vis_two_var_hist(my_runs, r, c, ["PeakAmp", "ChargeAveRange"], OPT = {"Show": True})
######################
```
:fast_forward: $\textcolor{orange}{RUN}$ (in `macros` folder)
```bash
   python3 0XVisEvent.py MergeDebug 1 0,1
```


The individual events of different channels can be visualized together and with AveWvf superposed.
![Grabación de pantalla desde 01-02-23 12 39 20(3)](https://user-images.githubusercontent.com/91522688/217506601-cdc2ab02-2281-49fb-ac2e-c378989945a5.gif)


This macro could be used to visualize histograms (with/without applying cuts). In the following picture you can see different options (not all at the same time):
![Grabación de pantalla desde 01-02-23 12 46 21](https://user-images.githubusercontent.com/91522688/217506651-a1859d58-5fdb-45ed-a703-3c80c9951a3e.gif)





***
# Look inside LIB <a ID="lib"></a>

## io_functions <a ID="io"></a> 

## ana_functions <a ID="ana"></a>

## wvf_functions <a ID="wvf"></a>

## vis_functions <a ID="vis"></a>

## dec_functions <a ID="dec"></a>

## fit_functions <a ID="fit"></a>





## EXTRA

:information_source: $\textcolor{lightblue}{Info}$
:fast_forward: $\textcolor{orange}{Example}$
:bulb: $\textcolor{white}{Tip}$
:space_invader:  $\textcolor{purple}{Issue}$
:heavy_check_mark: $\textcolor{lightgreen}{Success}$
:warning: $\textcolor{yellow}{Warning}$
:x: $\textcolor{red}{Error}$
:bangbang: $\textcolor{red}{Danger}$