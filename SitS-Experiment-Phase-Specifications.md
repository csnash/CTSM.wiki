All work done in /glade/work/cnash/
CTSM versions live in CTSM repo
* CTSM_control = forked from ESCOMP/CTSM github
* future versions of CTSM with src code changes will be branched from my CTSM fork and put into separate folders here. 

All cases live in cases_ctsm

**Phase 1 Experiments (Started 10/3/2019)**

Cases to run:
* Base run (p1c1) 
* Maximum +Ksat change across CONUS (p1kup)
* Maximum -Ksat change across CONUS (p1kdown)

Compset: I2000Clm50SpNldasGs
* 2000_DATM%NLDAS2_CLM50%Sp_SICE_SOCN_MOSART_SGLC_SWAV
* Nldas2 data atmosphere model
* CLM5.0 Defaults (Satellite Phenology)
* Runoff on (MOSART)
* Glacier stubbed
* Starting yr. 2000

Model grid: nldas2_rnldas2_mnldas2
* nldas2 land grid
* nldas2 runoff grid
* nldas ocean mask

Spin-up: https://escomp.github.io/ctsm-docs/doc/build/html/users_guide/running-special-cases/Spinning-up-the-Satellite-Phenology-Model-CLMSP-spinup.html
* Run 50 simulation years for SP = 10 years, 5 times
* .xmlchange RESUBMIT=5, STOP_OPTION=nyears, STOP_N=10, JOB_WALLCLOCK_TIME=6:00:00


