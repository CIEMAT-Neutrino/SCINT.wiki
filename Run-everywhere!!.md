## GaeJupyter <a ID="raw"></a>

It is posible to run from a browser with a CIEMAT tool, you only need a $\verb+afs+$ user.

Type in your browser:
```
https://gaejupyter.ciemat.es/

```

![gaejupyter](https://user-images.githubusercontent.com/80100549/219389148-45dbcb20-1b1c-4ee7-8de4-aad1525aa568.png)

And introduce your $\verb+afs+$ credentials. You will access to a launcher from which you can use terminals or jupyter notebooks as usual.

![launcher](https://user-images.githubusercontent.com/80100549/219389440-dd723bdb-ff6a-491f-9a12-5a260a336f9a.png)

Open a terminal and insert the following commands:

```
cd /home/nfs/user/**yourafsuser**

```
```
git clone https://github.com/CIEMAT-Neutrino/CYTHON_TOOLS.git

cd scripts

sh setup.sh

cd ../macros
```
```
python3 XXmacro.py InputFile
```
This way, we clone the repository to a location where you can move through the files (the CYTHON_TOOLS folder should appear in the sidebar). 

Warning: while sh setup.sh is running it will ask for a sudo password for installing the latex module. We are not sudo here, so we cannot install latex (do not worry about this).

In the input file you should introduce the information of the runs you want to analyse:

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
    PATH: ../data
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

(we are working on the visualization in jupyter notebooks)
