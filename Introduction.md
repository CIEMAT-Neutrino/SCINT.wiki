# Introduction <a ID="introduction"></a>
<p style='text-align: justify;'> This is a python library to process and analyze raw data from the <strong>IR02 laboratory</strong>.

We want:

* Classless structure, dictionaries hold all the run/ch information + the waveforms.   
* To avoid as much overcalculation as possible, in particular:
    * Calculate pedestal/charge/time values all at once and store them separately from the raw data
    * Prevent excessive memory usage when dealing with multiple runs.

We <strong>don't</strong> want:

* Complicated hierarchies
* Commented/uncommented lines with the same code but different runs/configs

The idea is that all the functions used are compatible between them and moreover, that the obtained output is suitable to be used with all the functions. The objectives of the library are scheduled as follow:

<strong>OBJECTIVES</strong>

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