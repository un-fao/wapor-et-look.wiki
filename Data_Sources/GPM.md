*[CHIRPS](./CHIRPS), [Copernicus DEM](./CopernicusDEM), [(Ag)ERA5](./ERA5), [GEOS-5](./GEOS-5), [Landsat](./Landsat), [MSG](./MSG), [Sentinel-2](./Sentinel-2), [VIIRS](./VIIRS) and [WorldCover](./WorldCover)*  *

## The Global Precipitation Measurement (GPM) IMERG   

NASA’s Integrated Multi-satellitE Retrievals for GPM (IMERG) Late product is used to calculate Interception.   

### Purpose of the data  

Precipitation data is used for the production of the following data components:  
 - GPM: Input to the estimation of [Interception at L1, L2 and L3](../WaPOR_data_components_and_methodology/AETI)    
 - CHIRPS: [L1 PCP](../WaPOR_data_components_and_methodology/PCP)

The L1 PCP product is based on the [Climate Hazards Group InfraRed Precipitation with Station data (CHIRPS)](../Data_Sources/CHIRPS) dataset. However, CHIRPS does not provide data above 50° N/S. To be able to estimate Interception above these latitudes, the GPM dataset is used as input for the Interception model.

### Approach  

The Global Precipitation Measurement (GPM) mission is an international network of satellites that provide next-generation global observations of rain and snow. Designed as a of the Tropical Rainfall Measuring Mission (TRMM),

The Climate Hazards Group InfraRed Precipitation with Station data (CHIRPS) is a 30+ year quasi-global rainfall dataset that covers all longitudes between the latitudes 50°S-50°N. Data is available from 1981 to near-present at a 0.05° resolution. The data combines satellite imagery with in-situ station data to create gridded rainfall time series for trend analysis and seasonal drought monitoring.  

### Challenges  

CHIRPS data is produced every 5 days and sometimes data delivery is delayed. In those cases an alternative source is used. CHIRPS does not provide data above 50°N. For this reason the Interception at L1 is calculated using [GEOS-5](./GEOS-5) precipitation.  

### Alternative resources  

In case GPM is not available, several other precipitation datasets exist, such as [GEOS-5](./GEOS-5), CHIRPS and GSMAP.