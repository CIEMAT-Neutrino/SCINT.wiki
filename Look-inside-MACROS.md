## 00Raw2Np <a ID="raw"></a>


Converts the $\verb+.dat+$ files from $\verb+/data/MONTH/raw+$ into $\verb+.npz+$ files at $\verb+/data/MONTH/npy+$ 
(se rompe si le pasas una run que no existe --> pmt problem)

```python
runs = []; channels = []
runs = np.append(runs,info["CALIB_RUNS"])
runs = np.append(runs,info["LIGHT_RUNS"])
runs = np.append(runs,info["ALPHA_RUNS"])
runs = np.append(runs,info["MUONS_RUNS"])

channels = np.append(channels,info["CHAN_TOTAL"])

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
Before runing the deconvolution macro make sure you have a clean laser/led signal that can be used as a template. The macro will load the alpha runs and rescale the light signal to the SPE amplitude according to AveWvfSPE calculated at calibration stage.

 - Firstly, the average wvfs are deconvolved. From these the gauss filter cut-off (from the wiener filter fit) is extracted and saved.
 - Secondly, the previous calculated gauss filter is applied to deconvolve the ADC wvfs.
 - Finally, the deconvolved wvfs are saved for further process using the standard workflow.  

```python
info = read_input_file(input_file)
channels = []
raw_runs = np.asarray(info["ALPHA_RUNS"]).astype(int)
dec_runs = np.asarray(info["LIGHT_RUNS"]).astype(int)
ref_runs = np.asarray(info["CALIB_RUNS"]).astype(int)
SiPM_OV = 1 # Choose between OV value for SiPM in alpha run (0, 1 or 2)
ana_ch = np.asarray(info["CHAN_TOTAL"]).astype(int)

# for run, ch in product(np.arange(0,len(raw_runs)),np.arange(0,len(ana_ch))):
for idx, run in enumerate(raw_runs):
    for jdx, ch in enumerate(ana_ch):
        my_runs = load_npy([run],[ch],preset="ANA",info=info,compressed=True)  # Select runs to be deconvolved (tipichaly alpha)     

        if "SiPM" in str(my_runs[run][ch]["Label"]):
            light_runs =  load_npy([dec_runs[SiPM_OV]],[ch],preset="CUTS",info=info,compressed=True) # Select runs to serve as dec template (tipichaly light)    
            single_runs = load_npy([ref_runs[SiPM_OV]],[ch],preset="CUTS",info=info,compressed=True) # Select runs to serve as dec template scaling (tipichaly SPE)   
        elif "SC" in str(my_runs[run][ch]["Label"]):
            light_runs =  load_npy([dec_runs[idx]],[ch],preset="CUTS",info=info,compressed=True) # Select runs to serve as dec template (tipichaly light)    
            single_runs = load_npy([ref_runs[idx]],[ch],preset="CUTS",info=info,compressed=True) # Select runs to serve as dec template scaling (tipichaly SPE)
        else:
            print("UNKNOWN DETECTOR LABEL!")
        
        keys = ["AveWvf","SER","AveWvf"] # keys contains the 3 labels required for deconvolution keys[0] = raw, keys[1] = det_response and keys[2] = deconvolution 

        generate_SER(my_runs, light_runs, single_runs)

        OPT = {
            "NOISE_AMP": 1,
            "FIX_EXP":True,
            "LOGY":True,
            "NORM":False,
            "FOCUS":False,
            "SHOW": True,
            "SHOW_F_SIGNAL":True,
            "SHOW_F_GSIGNAL":True,
            "SHOW_F_DET_RESPONSE":True,
            "SHOW_F_GAUSS":True,
            "SHOW_F_WIENER":True,
            "SHOW_F_DEC":True,
            "WIENER_BUFFER": 800,
            "THRLD": 1e-4,
            }

        deconvolve(my_runs,keys=keys,OPT=OPT)

        OPT = {
            "SHOW": False,
            "FIXED_CUTOFF": True
            }

        keys[0] = "ADC"
        keys[2] = "ADC"
        deconvolve(my_runs,keys=keys,OPT=OPT)

        save_proccesed_variables(my_runs,preset="DEC",info=info,force=True)
        del my_runs,light_runs,single_runs
```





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