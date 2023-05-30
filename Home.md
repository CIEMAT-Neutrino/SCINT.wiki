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
* [SUMMARY](#summary)
* [Getting Started - Setup](#setup)
* [How to RUN](#run)
    * [Linux](#linux)
    * [Windows](#windows)
* [Git TIPS](#git)

* [Look inside MACROS](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-MACROS)
    * [00Raw2Np.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-MACROS#00raw2np-)
    * [01PreProcess.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-MACROS#01preprocess-)
    * [02Processs.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-MACROS#02processs-)
    * [03Integration.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-MACROS#04integration-)
    * [04Calibration.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-MACROS#04calibration-)
    * [05Scintillation.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-MACROS#05scintillation-)
    * [06Deconvolution.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-MACROS#06deconvolution-)
    * [0XVisEvent.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-MACROS#0xvisevent-)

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
# SUMMARY <a ID="summary"></a>
For a quick summary or just as a reminder follow the next steps:

1.- Clone the repository:
```bash
   (sudo app install git)
   git clone https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS.git 
   cd CYTHON_TOOLS
   code .
```

2.- Install python3 and pip3:
```bash
   sudo apt update
   sudo apt install python3-pip
```

3.- Install the packages needed for the library to run:
```bash
   cd scripts
   sh setup.sh
```

4.- Have a look on the tutorial and templates folders to see how to visualize data and run the macros:
```bash
   cd 00Tutorial
   juptyer notebook Tutorial.ipynb
```
Whenever you are done with the tutorial and you want to perform your analysis (please!) move to the macros and notebooks folders.
This will allow us to keep the tutorial and templates folders as a reference for begginers.

You can also create an ```scratch``` folder to test your files locally without adding them to the .

5.- Run the macros:
```bash
   cd ../macros
   python3 XXmacro.py InputFile
```



# Getting started - Setup <a ID="setup"></a>

We recommend to use [VSCode](https://code.visualstudio.com/) as editor for begginers (and not so beginners).

Download the library by cloning it from GitHub with:

```bash
   (sudo app install git)
   git clone https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS.git 
   cd CYTHON_TOOLS
   code .
```

![clone_repository](https://user-images.githubusercontent.com/80100549/218748582-0a76e491-16c8-4672-a87f-568ca65320f6.png)

Please, create a branch for including changes in the library and if everything works as it should you could merge with the main one.

<img align="center" src="https://user-images.githubusercontent.com/80100549/218749017-8411bc0a-3a3b-4dc6-b28b-88bbdeda450d.png" height="400">
<img align="center" src="https://user-images.githubusercontent.com/80100549/218749075-2e6a301d-31d1-4e6d-bc44-df447f6a301d.png" height="400">

![name_branch](https://user-images.githubusercontent.com/80100549/218749089-f20ef239-a168-4d84-9c96-87ae5a832960.png)
<img align="center" src="https://user-images.githubusercontent.com/80100549/218749416-e3096903-a453-4be7-9155-dfaa2f32b083.png" height="400">

The library is arranged in the folders you see in the following image:

![clone](https://user-images.githubusercontent.com/80100549/216777145-573e716c-70ac-41c7-9bd1-a8873778e4d8.png)


$\verb+\scripts+$ → the scripts are used to configure the needed packages for the library

$\verb+\input+$ → input txt files are stored here and they are used as input in all the macros

$\verb+\lib+$ → libraries where all the functions are stored (see [LIB](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-LIB) section for more details)

$\verb+\macros+$ → macros we will run to analyse the data (see [MACROS](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/Look-inside-MACROS) for more details)

$\verb+\notebooks+$ → some useful notebooks for interactive visualization

If you have never worked with python you need to install it firstly with
```bash
   sudo apt update
   sudo apt install python3-pip
```

Second step is installing all the packages needed for the library to run. This is prepared in the $\verb+scripts+$ folder </p>

```bash
   cd scripts
   sh setup.sh
```

Which will install all the dependencies added as requirements in $\verb+requirements.txt+$ and $\verb+requirementsTeX.txt+$

![installation](https://user-images.githubusercontent.com/80100549/218751282-a3579036-0b89-41ba-bc51-7d6d8d76387a.png)



> :heavy_check_mark: $\textcolor{lightgreen}{SUCCESS}$
> Everything is working well.

Now you will have two new folders $\verb+\data+$ where we will store the raw and processed data and $\verb+\fit_data+$ where we will store txt files with results for the fits we perform.

The next step will be copy the raw data to start working with it. You can configure this in the $\verb+\copy_data.sh+$ script. 

```bash
   sh copy_data.sh AFS_USER (AFS_PCAE)
```
You need to provide your afs user to access the folder with the raw data which is stored in /pnfs/ciemat.es/data/neutrinos/. You can also introduce your pcae number otherwise a default configuration will be used.

![copy_data](https://user-images.githubusercontent.com/80100549/218751409-d9da51db-62f0-425b-85dc-9eb620133921.png)

By default it is configured to copy one run of each type of Feb22_2 campaign (our reference campagin) but later on you can change it! The copied data (from pnfs) are stored in $\verb+\/data/Feb22_2/raw/runXX+$

:space_invader:  $\color{purple}{Recommendation \rightarrow}$ It is recommended not to change the content of the scripts so that anyone can run the library from scratch with the initial configuration (except to include improvements, of course). If you want to reuse any, copy it to a folder with your name that is not updated with git (see  $\verb+.gitignore+$ file). :space_invader: 


> :bulb: $\color{white}{Tip:}$
>
> Now you can check the last script to get ideas on how the CYTHON TOOLs library works (```sh MergeDebug.sh```) However this is explained in more detail in the following sections.


***
***

> :information_source: $\color{lightblue}{Info}$
>
> Ideally we want to work in $\verb+/pnfs/ciemat.es/data/neutrinos/FOLDER+$ and so we would mount the folder in our computer with:     

```bash
   sshfs USER@pcaeXYZ.ciemat.es:/pnfs/ciemat.es/data/neutrinos/FOLDER ../data
```
:warning: Making sure empty data folder exists :warning: (you will need to change the name of your data folder created by the default configuration built with the setup script)

Once this is done we will find in the following distribution:                                                          

$\verb+data/MONTH/raw/runXX+$      with the waveY.dat files and                                                               

$\verb+data/MONTH/npy/runXX_chYY+$ with npz created. (npz_names=keys of the my_runs dict in the macros' workflow) 

***
***

# How to RUN <a ID="run"></a>

To perform the analysis we will run the different macros. All of them need as input a txt file where we include the information of the runs we are analysing. In the $\verb+/input+$ folder you will find examples of txt files where we choose the runs/ch.


:fast_forward: $\color{orange}{Example}$ $\verb+MergeDebug.txt+$

```raw
   # Do not use spaces " " except between KEYWORD and input variables
   # If input variables are a list, use "," as a separator

    ########################
    ####   DAQ INFO     ####
    ########################
    TYPE: ADC
    MODEL: 5725S
    BITS: 16384
    DYNAMIC_RANGE: 2
    SAMPLING: 4e-9

    ########################
    ####   RUNS INFO    ####
    ########################
    RAW_DATA: DAT
    MONTH: Feb22_2

    OV_LABEL: OV1

    MUONS_RUNS: 29
    LIGHT_RUNS: 9
    ALPHA_RUNS: 25
    CALIB_RUNS: 1,8

    CHAN_LABEL: SiPM0,PMT,SC
    CHAN_TOTAL: 0,4,6
    CHAN_POLAR: -1,-1,1
    CHAN_AMPLI: 250,50,1030

    ########################
    ####  CHARGE INFO   ####
    ########################
    TYPE: ChargeAveRange,ChargeRange
    REF: AveWvf
    I_RANGE: -1
    F_RANGE: 8
```

This input file could be introduced as a terminal argument when we run the macros otherwise it will be asked as an input afterwards.


## Linux <a ID="linux"></a>

All the previous instructions are based on a Linux operating system. In summary to run the macros you will need to type:

```bash
   cd ../macros
   python3 XXmacro.py InputFile
```

## Windows <a ID="windows"></a>

The procedure is very similar, here we summarize the principal steps to follow:

0.- Install [Git](https://git-scm.com/download/win) (to clone the repo)

1.- Clone the repository:

>   OPTION#1
> * Open command palette
> * Type clone (git)
> * Introduce the direction of the repository (https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS.git) 
> * Choose the folder to allocate the repository and open


>   OPTION#2
> *  From the TOOL_BAR select _Terminal_
> *  Open a new one  and select the $\verb+ \plus v +$ bottom
> *  Choose $\verb+ Git Bash+$ and run

```bash
    git clone https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS.git
    cd CYTHON_TOOLS
    code .
```

![git_bash](https://user-images.githubusercontent.com/80100549/218781555-233df5f9-9e55-4daf-bd8e-2220d753c22f.png)

![win_clone](https://user-images.githubusercontent.com/80100549/218781592-a52a7a6a-a824-4d06-aab2-d08672be72f2.png)


2.- Install python+[pip3](https://bootstrap.pypa.io/get-pip.py)
    - Install the recommended extensions for Python (VSCode suggestions)

```bash
   curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
   python --version
```
      
$\verb+OUTPUT --> Python X.XX.X+$

```bash
   python -m pip install --upgrade pip
```


![python](https://user-images.githubusercontent.com/80100549/218782513-44404d18-bdad-4bb5-b4f4-d68a41a473da.png)

![python_install](https://user-images.githubusercontent.com/80100549/218782671-304a9b2b-b413-44d5-a3cb-74c03d5d8c6e.png)


* Open cmd as administrator + VSCode WSL Extensions

```bash
   wsl --install
```

![wsl](https://user-images.githubusercontent.com/80100549/218782701-a3fbe9cf-1901-4b48-8aac-42b5dcc12393.png)

* Ideally with $\verb+ wsl +$ you can open VS ($\verb+ code . +$) and run the commands as in Linux


***

# Git TIPS <a ID="git"></a>

:bulb: 
To update the repository you have cloned you can run the following commands in a terminal:


```
git status #You will obtained the files you have changed or created. You can choose to add them (commit them) or ignore them (checkout)

git fetch #Updates the working tree with the repository in GitHub

git pull #Dowloads the updates to your local copy
```
More commands and info in the web ([git-cheat_sheet](https://about.gitlab.com/images/press/git-cheat-sheet.pdf))

<!-- ## EXTRA

:information_source: $\color{lightblue}{Info}$
:fast_forward: $\color{orange}{Example}$
:bulb: $\color{white}{Tip}$
:space_invader:  $\color{purple}{Issue}$
:heavy_check_mark: $\color{lightgreen}{Success}$
:warning: $\color{yellow}{Warning}$
:x: $\color{red}{Error}$
:bangbang: $\color{red}{Danger}$ -->