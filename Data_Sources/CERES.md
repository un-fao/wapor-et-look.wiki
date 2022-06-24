*[CERES](./Data_Sources/CERES), [CHIRPS](./Data_Sources/CHIRPS), [Copernicus DEM](./Data_Sources/CopernicusDEM), [(Ag)ERA5](./Data_Sources/ERA5), [FengYun](./Data_Sources/FengYun), [GEOS-5](./Data_Sources/GEOS-5), [MSG](./Data_Sources/MSG), [Landsat](./Data_Sources/Landsat),
[Sentinel-2](./Data_Sources/Sentinel-2), [Sentinel-3](./Data_Sources/Sentinel-3) and [VIIRS](./Data_Sources/VIIRS)*  

## CERES  

Atmospheric transmissivity determines the fraction of solar radiation that transverses through the atmosphere and reaches the Earth’s surface. Cloud cover information is used to quantify the transmissivity of the atmosphere for shortwave solar radiation. The [Clouds and the Earth’s Radiant Energy System (CERES) project](https://ceres.larc.nasa.gov/data/) provides satellite-based observations of Earth’s radiation budget and clouds. It uses measurements from CERES instruments flying on several satellites along with data from many other instruments.  

### Purpose of data  

As MSG shortwave radiation product is not available for Sri Lanka, the CERES cloud product is used to calculate daily transmissivity for final data processing of Sri Lanka which, in turn, is used to produce the [solar radiation](../Intermediate_Data_Components/SolarRadiation) data component for all levels in Sri Lanka.  

### Approach  

For historical data (>6months latency) CERES final products are used. These SYN1deg - Level 3 data hasa 6 months latency and a 1 degree spatial resolution.   

For final data (<6 months latency) the FLASHFlux Gridded Fluxes -Level 3 data with a 7 days latency is used. This product has a lower quality and is targeted to "applied science uses". It has the same spatial resolution as the final product.  

### Challenges  

The CERES product has a lower spatial resolution than [MSG](../Data_Sources/MSG). Also the Flash product is not available NRT and has data gaps. For NRT data processing and in the case of data gaps the [Feng Yun](../Data_Sources/FengYun) dataset is used (for Sri Lanka).

### Alternative sources  

[AgERA5](../Data_Sources/ERA5) has a solar radiation flux product that could serve as a backup.