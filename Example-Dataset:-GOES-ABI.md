Below are some notes on NOAA's GOES satellites, specifically focussing on the [Advanced Baseline Imager](https://www.goes-r.gov/spacesegment/abi.html) (ABI).


## GOES Satellites

### GOES-16
- Launched on 19 November 2016, operational since 18 December 2017
- Longitude central point: -75.2

### GOES-17 [no longer operational]
- Launched on 1 March 2018, operational from 12 February 2019 to 4 January 2023 at longitude -136.9
- Replaced by GOES-18 due to issues with its Advanced Baseline Imager (ABI) instrument
- Moved to longitude -104.7 (between GOES-16 and GOES-18) and serves as backup for the operational satellites

### GOES-18
- Launched on 1 March 2022, operational since 4 January 2023 (replaced GOES-17)
- Longitude central point: -136.9

## [GOES Instruments](https://www.goes-r.gov/spacesegment/instruments.html)

Earth-facing:
- Advanced Baseline Imager (ABI)
- Geostationary Lightning Mapper (GLM)]

Sun-facing:
- Extreme Ultraviolet and X-ray Irradiance Sensors (EXIS)
- Solar Ultraviolet Imager (SUVI)

Space environment:
- Magnetometer (MAG)
- Space Environment In-Situ Suite (SEISS)

## ABI Data

### Processing Levels

* Level-0: Raw instrument measurements
* Level-1B: Calibrated and geolocated radiances
* Level-2: Derived geophysical variables
* Level-3: Geophysical variables mapped on uniform space-time grid

### Level-1B: Spectral Bands & Resolution

<img width="617" alt="GOES-ABI-bands" src="https://github.com/spaceml-org/rs_tools/assets/33373979/93d673d1-2eca-4a4b-84a9-d9135e7d0dd7">

### Level-1B: Data Quality Flag

The Data Quality Flag (DQF) is provided with each radiance file, and shows the following values:
* 0 --> Good pixel quality
* 1 --> Conditionally usable pixel quality
* 2 --> Out of range pixel quality
* 3 --> No value pixel quality
* 4 --> Focal Plane Temperature Threshold Exceeded

### Level 2: Clear Sky Mask (ACM)
The [clear sky mask product](https://www.ncei.noaa.gov/access/metadata/landing-page/bin/iso?id=gov.noaa.ncdc:C01503) uses the GOES ABI visible, near-infrared and infrared bands to create a binary cloud mask where each pixel is either *cloudy* or *clear*.

ACM data is provided at the native 2km resolution on the ABI fixed grid for full disk, CONUS, and mesoscale coverage regions, at the same temporal resolution as ABI L1b data.

### Naming Conventions
GOES ABI Level 1b and 2 data are named according to the following [naming conventions](https://cimss.ssec.wisc.edu/goes/ABI_File_Naming_Conventions.pdf):

\<SE\>\_\<DSN\>\_\<PID\>\_\<Obs Start Date & Time\>\_\<Obs End Date & Time\>\_\<Creation Date & Time\>.\<FE\>

where:
- SE = System Environment
- DSN = Data Short Name
- PID = Platform Identifier
- Obs Start Date & Time = Observation Period Start Date & Time
- Obs End Date & Time = Observation Period End Date & Time
- Creation Date & Time = File Creation Date & Time
- FE = File Extension

### GOES Data Products:
#### ABI

['ABI-L1b-RadC', 'ABI-L1b-RadC-Reproc', 'ABI-L1b-RadF', 'ABI-L1b-RadF-Reproc', 'ABI-L1b-RadM', 'ABI-L2-ACHA2KMC', 'ABI-L2-ACHA2KMF', 'ABI-L2-ACHA2KMM', 'ABI-L2-ACHAC', 'ABI-L2-ACHAF', 'ABI-L2-ACHAM', 'ABI-L2-ACHP2KMC', 'ABI-L2-ACHP2KMF', 'ABI-L2-ACHP2KMM', 'ABI-L2-ACHTF', 'ABI-L2-ACHTM', 'ABI-L2-ACMC', 'ABI-L2-ACMF', 'ABI-L2-ACMM', 'ABI-L2-ACTPC', 'ABI-L2-ACTPF', 'ABI-L2-ACTPM', 'ABI-L2-ADPC', 'ABI-L2-ADPF', 'ABI-L2-ADPM', 'ABI-L2-AICEF', 'ABI-L2-AITAF', 'ABI-L2-AODC', 'ABI-L2-AODF', 'ABI-L2-BRFC', 'ABI-L2-BRFF', 'ABI-L2-BRFM', 'ABI-L2-CCLC', 'ABI-L2-CCLF', 'ABI-L2-CCLM', 'ABI-L2-CMIPC', 'ABI-L2-CMIPF', 'ABI-L2-CMIPM', 'ABI-L2-COD2KMF', 'ABI-L2-CODC', 'ABI-L2-CODF', 'ABI-L2-CPSC', 'ABI-L2-CPSF', 'ABI-L2-CPSM', 'ABI-L2-CTPC', 'ABI-L2-CTPF', 'ABI-L2-DMWC', 'ABI-L2-DMWF', 'ABI-L2-DMWM', 'ABI-L2-DMWVC', 'ABI-L2-DMWVF', 'ABI-L2-DMWVM', 'ABI-L2-DSIC', 'ABI-L2-DSIF', 'ABI-L2-DSIM', 'ABI-L2-DSRC', 'ABI-L2-DSRF', 'ABI-L2-DSRM', 'ABI-L2-FDCC', 'ABI-L2-FDCF', 'ABI-L2-FDCM', 'ABI-L2-FSCC', 'ABI-L2-FSCF', 'ABI-L2-FSCM', 'ABI-L2-LSAC', 'ABI-L2-LSAF', 'ABI-L2-LSAM', 'ABI-L2-LST2KMF', 'ABI-L2-LSTC', 'ABI-L2-LSTF', 'ABI-L2-LSTM', 'ABI-L2-LVMPC', 'ABI-L2-LVMPF', 'ABI-L2-LVMPM', 'ABI-L2-LVTPC', 'ABI-L2-LVTPF', 'ABI-L2-LVTPM', 'ABI-L2-MCMIPC', 'ABI-L2-MCMIPF', 'ABI-L2-MCMIPM', 'ABI-L2-RRQPEF', 'ABI-L2-RSRC', 'ABI-L2-RSRF', 'ABI-L2-SSTF', 'ABI-L2-TPWC', 'ABI-L2-TPWF', 'ABI-L2-TPWM', 'ABI-L2-VAAF']

#### GLM
['GLM-L2-LCFA']

#### EXIS
['EXIS-L1b-SFEU', 'EXIS-L1b-SFXR']

#### SUVI
['SUVI-L1b-Fe093', 'SUVI-L1b-Fe131', 'SUVI-L1b-Fe171', 'SUVI-L1b-Fe195', 'SUVI-L1b-Fe284', 'SUVI-L1b-He303']

#### MAG
['MAG-L1b-GEOF']

#### SEIS
['SEIS-L1b-EHIS', 'SEIS-L1b-MPSH', 'SEIS-L1b-MPSL', 'SEIS-L1b-SGPS']


## Working with Level-1B Data

GOES/ABI radiances are provided in $mW/m^2/sr/cm^{-1}$, i.e. the data is normalised to wavenumbers. In order to convert the data to $W/m^2/sr/um$, the data needs to be multiplied by $10^{-7}$; $mW = 10^{-3} W$, $cm^{-1} = 10^4 {um}$.

## Data Format & Access
GOES Data can be explored in the following buckets:

AWS:
- [GOES-16 AWS S3 Explorer](https://noaa-goes16.s3.amazonaws.com/index.html)
- [GOES-17 AWS S3 Explorer](https://noaa-goes17.s3.amazonaws.com/index.html)
- [GOES-18 AWS S3 Explorer](https://noaa-goes18.s3.amazonaws.com/index.html)

Google Cloud:
- [GOES-16 Google Cloud Bucket Explorer](https://console.cloud.google.com/storage/browser/gcp-public-data-goes-16)
- [GOES-17 Google Cloud Bucket Explorer](https://console.cloud.google.com/storage/browser/gcp-public-data-goes-17)
- [GOES-18 Google Cloud Bucket Explorer](https://console.cloud.google.com/storage/browser/gcp-public-data-goes-18) 

## Software Tools
> [GOES2GO](https://blaylockbk.github.io/goes2go/_build/html/index.html) - Software download 
* allows downloading of GOES data from AWS



## Q/A