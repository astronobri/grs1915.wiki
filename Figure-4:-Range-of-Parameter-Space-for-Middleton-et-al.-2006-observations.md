# fig4_calculations.py
This is a script for fitting three datasets from Middleton et al. 2006 with XSPEC using randomly sampled distance, inclination, and mass values. See Mills et al. 2021 for a description of the random sampling and Reid et al. 2014 for the relationships between distance, mass, and inclination.

This script starts from a middle distance of 8.6 kpc (Reid et al. 2014) and then branches out to lower and higher distances in order to fit them in XSPEC without causing fit errors (too big of a jump in parameter space will cause the XSPEC fit to not find a suitable fit without manual oversight).

RXTE Observation IDs (see Middleton et al. 2006, Table 2, labeled as (a), (b), and (c):
* (a) 20402-01-45-03
* (b) 10408-01-10-00
* (c) 10408-01-38-00

## Requirements for running this script:

### Software
* Python (the version used here is 3.9.13)
* XSPEC (the version used for this work is 12.10.1f 2019)

### Files
* files_3_20.xcm (defines the input data for XSPEC)
* spectra_10408-01-10-00.grp
* spectra_10408-01-38-00.grp
* spectra_20402-01-45-03.grp
* response_10408-01-10-00.rsp
* response_10408-01-38-00.rsp
* response_20402-01-45-03.rsp
* background_10408-01-10-00.pha
* background_10408-01-38-00.pha
* background_20402-01-45-03.pha

## Running this script from the command line terminal
`python fig4_calculations.py --xpsec_path='/your/path/to/bin/xspec' --nsamples=10`
* **xspec_path**: (string) path to your local xspec executable
* **nsamples**: the number of samples to generate for sampling distances, inclinations, and masses.

## Output files:
* fits_best.txt

This txt file contains the best fit parameters for a given distance, inclination, and mass. Columns are: 
* Mass (solar masses), 
* distance (kpc), 
* Luminosity (L_Edd), 
* inclination (degrees from the polar axis), 
* spin (a_* dimensionless parameter), and
* reduced chi^2 for each XSPEC fit.