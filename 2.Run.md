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

