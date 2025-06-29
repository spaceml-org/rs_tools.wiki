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

## GOES ABI Data Products

### Processing Levels

* Level-0: Raw instrument measurements
* Level-1B: Calibrated and geolocated radiances
* Level-2: Derived geophysical variables
* Level-3: Geophysical variables mapped on uniform space-time grid

### Product Naming Convention

- **C** = CONUS (Continental United States)
- **F** = Full Disk (Hemisphere) 
- **M** = Mesoscale (M1 or M2 domains)
- **2KM** = 2-kilometer resolution products
- **Reproc** = Reprocessed data

Data files are named according to the following [naming conventions](https://cimss.ssec.wisc.edu/goes/ABI_File_Naming_Conventions.pdf):

\<SE\>\_\<DSN\>\_\<PID\>\_\<Obs Start Date & Time\>\_\<Obs End Date & Time\>\_\<Creation Date & Time\>.\<FE\>

where:
- SE = System Environment
- DSN = Data Short Name
- PID = Platform Identifier
- Obs Start Date & Time = Observation Period Start Date & Time
- Obs End Date & Time = Observation Period End Date & Time
- Creation Date & Time = File Creation Date & Time
- FE = File Extension

---

### Level 1b Radiances

| Product Code | Product Name | Description |
|--------------|--------------|-------------|
| ABI-L1b-RadC | ABI Level 1b Radiances CONUS | Calibrated, geolocated radiance data for CONUS domain |
| ABI-L1b-RadC-Reproc | ABI Level 1b Radiances CONUS Reprocessed | Reprocessed calibrated radiance data for CONUS domain |
| ABI-L1b-RadF | ABI Level 1b Radiances Full Disk | Calibrated, geolocated radiance data for full disk |
| ABI-L1b-RadF-Reproc | ABI Level 1b Radiances Full Disk Reprocessed | Reprocessed calibrated radiance data for full disk |
| ABI-L1b-RadM | ABI Level 1b Radiances Mesoscale | Calibrated, geolocated radiance data for mesoscale domains |

---

### Level 2 Cloud Products

| Product Code | Product Name | Description | Notes | 
|--------------|--------------|-------------|-------------|
| ABI-L2-ACHA2KMC | ABI Cloud Height Algorithm 2km CONUS | Cloud top height, temperature, and pressure at 2km resolution over CONUS | Available on AWS from mid October 2024, after launch of GOES-19. |
| ABI-L2-ACHA2KMF | ABI Cloud Height Algorithm 2km Full Disk | Cloud top height, temperature, and pressure at 2km resolution over full disk | Available on AWS from mid October 2024, after launch of GOES-19. |
| ABI-L2-ACHA2KMM | ABI Cloud Height Algorithm 2km Mesoscale | Cloud top height, temperature, and pressure at 2km resolution over mesoscale | Available on AWS from mid October 2024, after launch of GOES-19. |
| ABI-L2-ACHAC | ABI Cloud Height Algorithm CONUS | Cloud top height, temperature, and pressure over CONUS |
| ABI-L2-ACHAF | ABI Cloud Height Algorithm Full Disk | Cloud top height, temperature, and pressure over full disk | 10 km resolution at nadir. |
| ABI-L2-ACHAM | ABI Cloud Height Algorithm Mesoscale | Cloud top height, temperature, and pressure over mesoscale |
| ABI-L2-ACHP2KMC | ABI Cloud Height Algorithm Phase 2km CONUS | Cloud phase identification at 2km resolution over CONUS | Available on AWS from mid October 2024, after launch of GOES-19. | Available on AWS from mid October 2024, after launch of GOES-19. |
| ABI-L2-ACHP2KMF | ABI Cloud Height Algorithm Phase 2km Full Disk | Cloud phase identification at 2km resolution over full disk | Available on AWS from mid October 2024, after launch of GOES-19. | Available on AWS from mid October 2024, after launch of GOES-19. |
| ABI-L2-ACHP2KMM | ABI Cloud Height Algorithm Phase 2km Mesoscale | Cloud phase identification at 2km resolution over mesoscale | Available on AWS from mid October 2024, after launch of GOES-19. | Available on AWS from mid October 2024, after launch of GOES-19. |
| ABI-L2-ACHTF | ABI Cloud Height Algorithm Temperature Full Disk | Cloud top temperature over full disk |
| ABI-L2-ACHTM | ABI Cloud Height Algorithm Temperature Mesoscale | Cloud top temperature over mesoscale |
| ABI-L2-ACMC | ABI Clear Sky Mask CONUS | Clear sky mask identifying cloud-free pixels over CONUS |
| ABI-L2-ACMF | ABI Clear Sky Mask Full Disk | Clear sky mask identifying cloud-free pixels over full disk |
| ABI-L2-ACMM | ABI Clear Sky Mask Mesoscale | Clear sky mask identifying cloud-free pixels over mesoscale |
| ABI-L2-ACTPC | ABI Cloud Top Phase CONUS | Cloud phase (ice/water/mixed) identification over CONUS |
| ABI-L2-ACTPF | ABI Cloud Top Phase Full Disk | Cloud phase (ice/water/mixed) identification over full disk |
| ABI-L2-ACTPM | ABI Cloud Top Phase Mesoscale | Cloud phase (ice/water/mixed) identification over mesoscale |
| ABI-L2-CCLC | ABI Cloud Cover Layers CONUS | Multi-layer cloud detection over CONUS |
| ABI-L2-CCLF | ABI Cloud Cover Layers Full Disk | Multi-layer cloud detection over full disk |
| ABI-L2-CCLM | ABI Cloud Cover Layers Mesoscale | Multi-layer cloud detection over mesoscale |
| ABI-L2-COD2KMF | ABI Cloud Optical Depth 2km Full Disk | Cloud optical depth at 2km resolution over full disk | Available on AWS from mid October 2024, after launch of GOES-19. |
| ABI-L2-CODC | ABI Cloud Optical Depth CONUS | Cloud optical depth over CONUS |
| ABI-L2-CODF | ABI Cloud Optical Depth Full Disk | Cloud optical depth over full disk |
| ABI-L2-CPSC | ABI Cloud Particle Size CONUS | Cloud particle effective radius over CONUS |
| ABI-L2-CPSF | ABI Cloud Particle Size Full Disk | Cloud particle effective radius over full disk |
| ABI-L2-CPSM | ABI Cloud Particle Size Mesoscale | Cloud particle effective radius over mesoscale |
| ABI-L2-CTPC | ABI Cloud Top Pressure CONUS | Cloud top pressure over CONUS |
| ABI-L2-CTPF | ABI Cloud Top Pressure Full Disk | Cloud top pressure over full disk |

---

### Level 2 Imagery Products

| Product Code | Product Name | Description |
|--------------|--------------|-------------|
| ABI-L2-CMIPC | ABI Cloud and Moisture Imagery CONUS | Single-band cloud and moisture imagery over CONUS |
| ABI-L2-CMIPF | ABI Cloud and Moisture Imagery Full Disk | Single-band cloud and moisture imagery over full disk |
| ABI-L2-CMIPM | ABI Cloud and Moisture Imagery Mesoscale | Single-band cloud and moisture imagery over mesoscale |
| ABI-L2-MCMIPC | ABI Multi-band Cloud and Moisture Imagery CONUS | Multi-band cloud and moisture imagery over CONUS |
| ABI-L2-MCMIPF | ABI Multi-band Cloud and Moisture Imagery Full Disk | Multi-band cloud and moisture imagery over full disk |
| ABI-L2-MCMIPM | ABI Multi-band Cloud and Moisture Imagery Mesoscale | Multi-band cloud and moisture imagery over mesoscale |

---

### Level 2 Atmospheric Products

| Product Code | Product Name | Description |
|--------------|--------------|-------------|
| ABI-L2-ADPC | ABI Aerosol Detection CONUS | Aerosol detection and properties over CONUS |
| ABI-L2-ADPF | ABI Aerosol Detection Full Disk | Aerosol detection and properties over full disk |
| ABI-L2-ADPM | ABI Aerosol Detection Mesoscale | Aerosol detection and properties over mesoscale |
| ABI-L2-AODC | ABI Aerosol Optical Depth CONUS | Aerosol optical depth at 550nm over CONUS |
| ABI-L2-AODF | ABI Aerosol Optical Depth Full Disk | Aerosol optical depth at 550nm over full disk |
| ABI-L2-DMWC | ABI Derived Motion Winds CONUS | Atmospheric motion vectors over CONUS |
| ABI-L2-DMWF | ABI Derived Motion Winds Full Disk | Atmospheric motion vectors over full disk |
| ABI-L2-DMWM | ABI Derived Motion Winds Mesoscale | Atmospheric motion vectors over mesoscale |
| ABI-L2-DMWVC | ABI Derived Motion Winds Vapor CONUS | Water vapor-derived motion vectors over CONUS |
| ABI-L2-DMWVF | ABI Derived Motion Winds Vapor Full Disk | Water vapor-derived motion vectors over full disk |
| ABI-L2-DMWVM | ABI Derived Motion Winds Vapor Mesoscale | Water vapor-derived motion vectors over mesoscale |
| ABI-L2-LVMPC | ABI Legacy Vertical Moisture Profile CONUS | Atmospheric moisture profile over CONUS |
| ABI-L2-LVMPF | ABI Legacy Vertical Moisture Profile Full Disk | Atmospheric moisture profile over full disk |
| ABI-L2-LVMPM | ABI Legacy Vertical Moisture Profile Mesoscale | Atmospheric moisture profile over mesoscale |
| ABI-L2-LVTPC | ABI Legacy Vertical Temperature Profile CONUS | Atmospheric temperature profile over CONUS |
| ABI-L2-LVTPF | ABI Legacy Vertical Temperature Profile Full Disk | Atmospheric temperature profile over full disk |
| ABI-L2-LVTPM | ABI Legacy Vertical Temperature Profile Mesoscale | Atmospheric temperature profile over mesoscale |
| ABI-L2-RRQPEF | ABI Rainfall Rate Full Disk | Quantitative precipitation estimation over full disk |
| ABI-L2-TPWC | ABI Total Precipitable Water CONUS | Total precipitable water over CONUS |
| ABI-L2-TPWF | ABI Total Precipitable Water Full Disk | Total precipitable water over full disk |
| ABI-L2-TPWM | ABI Total Precipitable Water Mesoscale | Total precipitable water over mesoscale |
| ABI-L2-VAAF | ABI Volcanic Ash Detection Full Disk | Volcanic ash detection and height over full disk |

---

### Level 2 Surface Products

| Product Code | Product Name | Description |
|--------------|--------------|-------------|
| ABI-L2-BRFC | ABI Land Surface Bidirectional Reflectance CONUS | Land surface bidirectional reflectance factor over CONUS |
| ABI-L2-BRFF | ABI Land Surface Bidirectional Reflectance Full Disk | Land surface bidirectional reflectance factor over full disk |
| ABI-L2-BRFM | ABI Land Surface Bidirectional Reflectance Mesoscale | Land surface bidirectional reflectance factor over mesoscale |
| ABI-L2-DSIC | ABI Derived Stability Indices CONUS | Atmospheric stability indices over CONUS |
| ABI-L2-DSIF | ABI Derived Stability Indices Full Disk | Atmospheric stability indices over full disk |
| ABI-L2-DSIM | ABI Derived Stability Indices Mesoscale | Atmospheric stability indices over mesoscale |
| ABI-L2-DSRC | ABI Downward Shortwave Radiation CONUS | Surface downward shortwave radiation over CONUS |
| ABI-L2-DSRF | ABI Downward Shortwave Radiation Full Disk | Surface downward shortwave radiation over full disk |
| ABI-L2-DSRM | ABI Downward Shortwave Radiation Mesoscale | Surface downward shortwave radiation over mesoscale |
| ABI-L2-FDCC | ABI Fire Detection and Characterization CONUS | Fire/hot spot detection over CONUS |
| ABI-L2-FDCF | ABI Fire Detection and Characterization Full Disk | Fire/hot spot detection over full disk |
| ABI-L2-FDCM | ABI Fire Detection and Characterization Mesoscale | Fire/hot spot detection over mesoscale |
| ABI-L2-FSCC | ABI Fractional Snow Cover CONUS | Fractional snow cover over CONUS |
| ABI-L2-FSCF | ABI Fractional Snow Cover Full Disk | Fractional snow cover over full disk |
| ABI-L2-FSCM | ABI Fractional Snow Cover Mesoscale | Fractional snow cover over mesoscale |
| ABI-L2-LSAC | ABI Land Surface Albedo CONUS | Land surface albedo over CONUS |
| ABI-L2-LSAF | ABI Land Surface Albedo Full Disk | Land surface albedo over full disk |
| ABI-L2-LSAM | ABI Land Surface Albedo Mesoscale | Land surface albedo over mesoscale |
| ABI-L2-LST2KMF | ABI Land Surface Temperature 2km Full Disk | Land surface temperature at 2km resolution over full disk |
| ABI-L2-LSTC | ABI Land Surface Temperature CONUS | Land surface temperature over CONUS |
| ABI-L2-LSTF | ABI Land Surface Temperature Full Disk | Land surface temperature over full disk |
| ABI-L2-LSTM | ABI Land Surface Temperature Mesoscale | Land surface temperature over mesoscale |
| ABI-L2-RSRC | ABI Reflected Shortwave Radiation CONUS | Top-of-atmosphere reflected shortwave radiation over CONUS |
| ABI-L2-RSRF | ABI Reflected Shortwave Radiation Full Disk | Top-of-atmosphere reflected shortwave radiation over full disk |
| ABI-L2-SSTF | ABI Sea Surface Temperature Full Disk | Sea surface (skin) temperature over full disk |

---

### Special Products

| Product Code | Product Name | Description |
|--------------|--------------|-------------|
| ABI-L2-AICEF | ABI Antarctic Ice Concentration Full Disk | Sea ice concentration over Antarctica |
| ABI-L2-AITAF | ABI Antarctic Ice/Land/Ocean Mask Full Disk | Surface type classification over Antarctica |

---

### Spectral Bands & Resolution

<img width="617" alt="GOES-ABI-bands" src="https://github.com/spaceml-org/rs_tools/assets/33373979/93d673d1-2eca-4a4b-84a9-d9135e7d0dd7">

### Data Quality Flag

The Data Quality Flag (DQF) is provided with each radiance file, and shows the following values:
* 0 --> Good pixel quality
* 1 --> Conditionally usable pixel quality
* 2 --> Out of range pixel quality
* 3 --> No value pixel quality
* 4 --> Focal Plane Temperature Threshold Exceeded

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