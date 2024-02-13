Below are some notes on NOAA's GOES satellites, specifically focussing on the [Advanced Baseline Imager](https://www.goes-r.gov/spacesegment/abi.html) (ABI).


## GOES Satellites

### GOES-16
- Launched on 19 November 2016
- Longitude central point: -75

### GOES-17

### GOES-18
- Launched on 1 March 2022
- Longitude central point: -137

### [GOES-16 Instruments](https://www.goes-r.gov/spacesegment/instruments.html)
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
### Level 1b: Spectral Bands and Resolution

<img width="617" alt="GOES-ABI-bands" src="https://github.com/spaceml-org/rs_tools/assets/33373979/93d673d1-2eca-4a4b-84a9-d9135e7d0dd7">

### Level 2: Cloud Mask


## Naming Convention
GOES ABI Level 1b and 2 data are named according to the following [naming conventions](https://cimss.ssec.wisc.edu/goes/ABI_File_Naming_Conventions.pdf)

\<SE\>_\<DSN\>_\<PID\>_\<Obs Start Date & Time\>_\<Obs End Date & Time\>_\<Creation Date & Time\>.\<FE\>

where:
- SE = System Environment
- DSN = Data Short Name
- PID = Platform Identifier
- Obs Start Date & Time = Observation Period Start Date & Time
- Obs End Date & Time = Observation Period End Date & Time
- Creation Date & Time = File Creation Date & Time
- FE = File Extension

## Software Tools
> [GOES2GO](https://blaylockbk.github.io/goes2go/_build/html/index.html) - Software download 
* allows downloading of GOES data from AWS


## Q/A