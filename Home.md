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
* [Look inside LIB](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-LIB)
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

<!-- ## Windows <a ID="windows"></a>


## MacOS <a ID="macos"></a> -->


***


<!-- ## EXTRA

:information_source: $\textcolor{lightblue}{Info}$
:fast_forward: $\textcolor{orange}{Example}$
:bulb: $\textcolor{white}{Tip}$
:space_invader:  $\textcolor{purple}{Issue}$
:heavy_check_mark: $\textcolor{lightgreen}{Success}$
:warning: $\textcolor{yellow}{Warning}$
:x: $\textcolor{red}{Error}$
:bangbang: $\textcolor{red}{Danger}$ -->