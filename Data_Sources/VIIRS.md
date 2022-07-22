*[CERES](../Data_Sources/CERES), [CHIRPS](../Data_Sources/CHIRPS), [Copernicus DEM](../Data_Sources/CopernicusDEM), [(Ag)ERA5](../Data_Sources/ERA5), [FengYun](../Data_Sources/FengYun), [GEOS-5](../Data_Sources/GEOS-5), [MSG](../Data_Sources/MSG), [Landsat](../Data_Sources/Landsat),
[Sentinel-2](../Data_Sources/Sentinel-2), [Sentinel-3](../Data_Sources/Sentinel-3) and [VIIRS](../Data_Sources/VIIRS)*  

## VIIRS  
 
The VIIRS instrument is the primary source for the [Land Surface Temperature (LST)](../Intermediate_Data_Components/LST) data at level 2 and a secondary source for LST at level 3.   

### Purpose of the data  

Land Surface Temperature data is used for the production of the following data component:  
 - Input to the thermal sharpening procedure to produce [soil moisture](../WaPOR_data_components_and_methodology/RSM) stress for Level 2 and 3   

### Approach  

The Visible Infrared Imaging Radiometer Suite (VIIRS) instrument is aboard the joint NASA/NOAA Suomi National Polar-orbiting Partnership (Suomi NPP, launched October 2011) and National Oceanic and Atmospheric Administration (NOAA-20, launched November 2017) satellites. VIIRS was developed based on the experiences and lessons from both Terra and Aqua MODIS. There are currently 3 more missions planned: JPSS-2 in September 2022, JPSS-3 in 2017 and JPSS-4 in 2032.  

VIIRS has 22 channels ranging from 0.41 μm to 12.01 μm. Five of these channels are high resolution image bands (375m) and sixteen serve as moderate-resolution bands. NASA provides VIIRS Land Surface Temperature and Emissivity data product based on three thermal infrared bands (M14, M15 and M16) of 750m at nadir (VPN21_L2). 
As the VIIRS Brightness Temperature layer (band I5) provides a higher resolution than the Land Surface Temperature and Emissivity data product (750m), it is used as input for deriving the LST with a  resolution at 375m. This layer provides the brightness temperature in Kelvin (K) calculated from top-of-the-atmosphere radiances. It does not provide an accurate temperature of either clouds nor the land surface, but it does show relative temperature differences. The VIIRS Brightness Temperature layer is calculated from VIIRS Calibrated Radiances (VNP02/VJ102) and is available from the Suomi NPP  satellite and NOAA-20 satellite.  

Brightness temperature is converted to land surface temperature using the surface emissivity: land surface temperature equals the brighness temperature divided by the emissivity. The surface emissivity accounts for the fact that the land surface is not a perfect black body (where the surface emissivity would be equal to 1). Surface emissivity may range from 0.9 for bare soils to close to 1 for vegetation. Emissivity is estimated using the simplified Normalised Difference Vegetation Index (NDVI) thresholds method  (SNDVI<sup>THM</sup>) developed by Sobrino et al (2008).  
 
First the fractional vegetation cover (FVC) is  calculated from the NDVI:  
 
![LST1a.png](https://bitbucket.org/repo/LbaLA5k/images/2825906096-LST1a.png)  

The SNDVI<sup>THM</sup> method uses NDVI thresholds to distinguish between soil pixels (NDVI < 0.2) and pixels of full vegetation (NDVI > 0.5). For soil pixels it is assumed that the emissivity is equal to soil emissivity, estimated at 0.97. For full vegetation pixels the emissivity is equal to vegetation emissivity, estimated at 0.985.  For those pixels composed of soil and vegetation (mixed pixels) the emissivity is calculated using the soil and vegetation emissivity and the fractional vegetation cover FVC:   

![LST1b.png](https://bitbucket.org/repo/LbaLA5k/images/266652603-LST1b.png)  

The VIIRS sensor was designed to extend and improve upon the series of measurements initiated by its predecessors, among which the Moderate Resolution Imaging Spectroradiometer (MODIS) used in version 1 and 2. Active since 2011, VIIRS offers a relatively large archive with historical remote sensing data, and since future missions are already planned, data continuation is also ensured. This makes it a stable and consistent data source for WaPOR data components.   

All VIIRS data are freely available from the [Level-1 and Atmosphere Archive & Distribution System (LAADS) Distributed Active Archive Center (DAAC) platform](https://ladsweb.modaps.eosdis.nasa.gov/missions-and-measurements/science-domain/viirs-L1#viirs), which provides access to global science data products as the VIIRS data. 

### Challenges  

The spatial resolution of the LST product that can be derived from the VIIRS Brightness Temperature data product (375m)  does not meet the required spatial resolution of level 2 and level 3, that is 100m and 30m respectively. Therefore, a thermal sharpening technique is needed to provide the LST inputs with the correct resolution and quality.  

### Alternative sensors  

In case of failure of the VIIRS sensors, the following back-ups could be used, listed in order of importance:  
 ‐ Sentinel-3, launched in 2016, with its on-board sensors OLCI and SLSTR, can provide information on land reflectance and land surface temperature in resolutions of 300 and 1000m respectively.  
 ‐ MODIS Land Surface Temperature and Emissivity (LST/E) products provide per-pixel temperature and emissivity values on a daily basis at 1 km spatial resolution. Both Aqua and Terra MODIS have reached the end of its design life but are still operational.