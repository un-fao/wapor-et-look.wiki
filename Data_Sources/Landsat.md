*[CERES](./Data_Sources/CERES), [CHIRPS](./Data_Sources/CHIRPS), [Copernicus DEM](./Data_Sources/CopernicusDEM), [(Ag)ERA5](./Data_Sources/ERA5), [FengYun](./Data_Sources/FengYun), [GEOS-5](./Data_Sources/GEOS-5), [MSG](./Data_Sources/MSG), [Landsat](./Data_Sources/Landsat),
[Sentinel-2](./Data_Sources/Sentinel-2), [Sentinel-3](./Data_Sources/Sentinel-3) and [VIIRS](./Data_Sources/VIIRS)*  

## Landsat  

The Landsat satellites are together with [Sentinel-2 data](../Data_Sources/Sentinel-2) the primary source for 30m optical and [LST](../Intermediate_Data_Components/LST) data. The Landsat program started in 1972 with the Landsat 1 satellite. Currently the 9th Landsat satellite (launched in 2021) is orbiting the Earth, carrying the Operational Land Imager (OLI-2) and Thermal Infrared Sensor (TIRS-2). Furthermore Landsat 8 (2013-present) and Landsat 7 (2009-present) are also still operational.  

### Purpose of data  

Landsat data is used for the production of the following data components:  
 ‐ [Surface albedo](../Intermediate_Data_Components/ALB) at Level 3  
 ‐ [NDVI](../Intermediate_Data_Components/NDVI)/[fAPAR](../Intermediate_Data_Components/fAPAR) composites for Level 3  
 ‐ [Land surface temperature](../Intermediate_Data_Components/LST) at Level 3  
 ‐ [Land Cover and Crop Classification](../WaPOR_data_components_and_methodology/LCC) at Level 3  

### Approach  

All Landsat optical and thermal bands except the panchromatic band are used. Generally the USGS Landsat Level 1 standard terrain corrected product is used. If necessary (Landsat 7) the Digital Numbers are converted to radiance using the methodology prescribed by USGS (2019). In order to remove the effects of varying atmospheric conditions across all Landsat images in the time series, atmospheric correction is done using SMAC (Simplified Model for Atmospheric Correction) after H. Rahman & G. Dedieu (1994). Cloud masking is done manually. All gaps in Landsat 7 data that are affected by the scan line corrector (SLC) error are filled using the method proposed by Chen et al (2011).  

To derive land surface temperature, for Landsat 5 and 7, the method described in Jiménez-Muñoz et al. (2009) is used and for Landsat 8, the method described in Rozenstein, et al. (2014) is used.  

### Challenges  

The amount of Landsat data available in archives was not constant over time, location, and  sensor, due to sensor issues, reception capabilities (ground stations) and selective acquisition (payload, cost constraints). 
Landsat 7 developed a problem with its scan-line corrector, leading to reduced data quality, affecting Landsat 7 data from June 2003 onwards.  

Another challenge when producing time series is the high cloud cover that occurs over certain areas.  

### Alternative sources  

Alternative sources of freely available, moderate resolution multi-spectral (in VNIR) satellite sensors exist that could be used as alternatives if significant data gaps in the Landsat archives occur for a Level 3 ROI.   

These are as follows:  
 - [Sentinel-2A and 2B data](../Data_Sources/Sentinel-2) are available from 2015 and 2017 respectively. Its VNIR bands are at 10m resolution and compare well with those of Landsat 8. The Sentinel-2 constellation can serve as back up for recent data acquisitions.  Unfortunately, Sentinel-2 satellites do not have thermal bands.  
 - ASTER onboard Terra has VNIR data at 15 m resolution and thermal infrared bands at 90m resolution. It has a temporal extent from 2000 to present but data has only been acquired for areas that have been requested in the past. Spectrally, ASTER’s Green, Red and NIR bands compare well with those of Landsat 7 ETM.  
 - CBERS (China Brazil Resource Satellite) has VNIR and thermal sensors (CCD, PANMUX, IRMSS) which are spectrally similar to Landsat. , CBERS-2B and CBERS 4 form potential alternative data sources within the period of interest. Limited data is freely available from INPE for Africa.