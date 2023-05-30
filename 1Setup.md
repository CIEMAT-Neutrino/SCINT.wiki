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