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
* [Git TIPS](#git)

* [Getting Started - Setup](#https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/1.Setup)
* [How to RUN](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/2.Run)
    * [Linux](#linux)
    * [Windows](#windows)

* [Look inside MACROS](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/3.Look-inside-MACROS)
    * [00Raw2Np.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/3.Look-inside-MACROS#00raw2np-)
    * [01PreProcess.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/3.Look-inside-MACROS#01preprocess-)
    * [02Processs.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/3.Look-inside-MACROS#02processs-)
    * [03Integration.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/3.Look-inside-MACROS#04integration-)
    * [04Calibration.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/3.Look-inside-MACROS#04calibration-)
    * [05Scintillation.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/3.Look-inside-MACROS#05scintillation-)
    * [06Deconvolution.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/3.Look-inside-MACROS#06deconvolution-)
    * [0XVisEvent.py](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/3.Look-inside-MACROS#0xvisevent-)

* [Look inside LIB](https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS/wiki/4.Look-inside-LIB)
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