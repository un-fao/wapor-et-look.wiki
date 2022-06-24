*[CERES](./Data_Sources/CERES), [CHIRPS](./Data_Sources/CHIRPS), [Copernicus DEM](./Data_Sources/CopernicusDEM), [(Ag)ERA5](./Data_Sources/ERA5), [FengYun](./Data_Sources/FengYun), [GEOS-5](./Data_Sources/GEOS-5), [MSG](./Data_Sources/MSG), [Landsat](./Data_Sources/Landsat),
[Sentinel-2](./Data_Sources/Sentinel-2), [Sentinel-3](./Data_Sources/Sentinel-3) and [VIIRS](./Data_Sources/VIIRS)*  

## GEOS-5  

The Goddard Earth Observing System Model, Version 5 (GEOS-5) uses the Earth System Modeling Framework (ESMF). The GEOS-5 Data Assimilation System (GEOS-5 DAS) integrates the GEOS-5 Atmospheric Global Climate Model (GEOS-5 AGCM) with the Gridpoint Statistical Interpolation (GSI) atmospheric analysis developed jointly with NOAA/NCEP/EMC.  

### Purpose of data  

This data is used to produce NRT [NPP](../WaPOR_data_components_and_methodology/NPP) and [relative soil moisture content](../WaPOR_data_components_and_methodology/RSM) for Level 1, 2 and 3. For the final data processing the meteorological data is derived from [(Ag)ERA5](../Data_Sources/ERA5).  

### Approach  

The GEOS-5 systems are being developed by the Global Modeling and Assimilation Office (GMAO) to support NASA's earth science research. The data are available for download from the [NASA ftp-site](ftp://gmao_ops@ftp.nccs.nasa.gov/fp/das/). Data is freely available with a time-step of 6 hours. The data is also available as [OpenDap data](http://opendap.nccs.nasa.gov/). GEOS-5 data is available from 21 February 2014.  

The datasets used are air temperature at 2m height, sea level pressure, specific humidity at 2 m above the displacement height and wind speed in the east-west and north-south direction, total column water vapor, total column ozone, total aerosol angstrom parameter, total aerosol extinction AOT.  

Surface pressure is derived from sea level pressure [slp]. Relative humidity is derived from actual vapor pressure and saturated vapor pressure calculated using GEOS-5 specific humidity at 2 m above the displacement height [qv2m], GEOS-5 sea level pressure [slp], and air temperature at 2m [t2m]. Wind speed is derived using eastward [u10m] and northward [v10m] wind speed components. Clear-sky radiation derived using GEOS5 total column water vapor [tqv], GEOS5 total column ozone [to3], and GEOS5 aerosols: total aerosol angstrom parameter (470-870 nm) [totangstr], total aerosol extinction AOT (550 nm) [totexttau].  

### Challenges  

The coarse resolution of the data makes it impossible to obtain location-specific [meteo data](../Intermediate_Data_Components/Weather). In mountainous regions corrections are made for elevation using a [digital elevation model](./Data_Sources/CopernicusDEM).  

### Alternative sources  

 - MERRA for the period spanning 1979 to February 2016
 - [ERA5 and AgERA5](../Data_Sources/ERA5) from 1979 to present (not yet available at the start of WaPOR version 2)