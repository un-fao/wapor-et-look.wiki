*[CERES](./Data_Sources/CERES), [CHIRPS](./Data_Sources/CHIRPS), [Copernicus DEM](./Data_Sources/CopernicusDEM), [(Ag)ERA5](./Data_Sources/ERA5), [FengYun](./Data_Sources/FengYun), [GEOS-5](./Data_Sources/GEOS-5), [MSG](./Data_Sources/MSG), [Landsat](./Data_Sources/Landsat),
[Sentinel-2](./Data_Sources/Sentinel-2), [Sentinel-3](./Data_Sources/Sentinel-3) and [VIIRS](./Data_Sources/VIIRS)*  

## MSG  

Atmospheric transmissivity determines the fraction of solar radiation that transverses through the atmosphere and reaches the Earth’s surface. Cloud cover information is used to quantify the transmissivity of the atmosphere for shortwave solar radiation. The [Meteosat Second Generation (MSG)](../Data_Sources/MSG) geostationary satellite measures cloud cover with time steps of 15 minutes. Cleaned-up and geo-corrected cloud cover data is provided as part of the Cloud Physical Properties (CPP) algorithm development by the Royal Netherlands Meteorological Institute (KNMI) in the Netherlands. The down-welling surface fluxes provided by the algorithm are reliable inputs for calculating daily transmissivity.  

### Purpose of data  

The MSG shortwave radiation product is used to calculate daily transmissivity which, in turn, is used to produce the solar radiation data component for all levels.  

### Approach  

KNMI produces several products within the Cloud Physical Properties algorithm based on the MSG Spinning Enhanced Visible and InfraRed Imager (SEVIRI) sensor. One of these products is a shortwave radiation product in the form of 15-minute surface downwelling solar radiation (“sds”), in total 48 files per day. This product has a resolution of 4 km and is downloaded NRT.  

Data can be obtained from EUMETSAT's Climate Monitoring Satellite Application Facility (CM-SAF).  

### Challenges  

The coarse resolution of the data will have an effect on the estimation of solar radiation at higher levels. At the moment no higher resolution data is available for the project area.  

Also the required MSG dataset is not available for e.g. Sri Lanka.  

### Alternative sources  

The GEOS-5 data assimilation system may deliver the same information but at a coarse resolution. In the case of historical processing, and the final run of the analysis,  the AgERA5 Solar radiation flux product will be used as the alternative source.  This dataset is produced on behalf of the Copernicus Climate Change Service, is based on the hourly ECMWF ERA5 data at surface level, and has a finer horizontal resolution of 0.1° x 0.1°. Due to the 8 days latency of the product, it will be used only the final run and historical processing.