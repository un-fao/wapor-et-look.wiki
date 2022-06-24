*[Albedo](./Intermediate_Data_Components/ALB), [fAPAR](./Intermediate_Data_Components/fAPAR), [Land Surface Temperature](./Intermediate_Data_Components/LST), [Light Use Efficiency (LUE)](./Intermediate_Data_Components/LUE), [NDVI ](./Intermediate_Data_Components/NDVI), [Precipitation](./Intermediate_Data_Components/Precipitation), [Solar radiation](./Intermediate_Data_Components/SolarRadiation), [Statics](./Intermediate_Data_Components/Statics) and [Weather data](./Intermediate_Data_Components/Weather)*  

## Surface Albedo  

Albedo from the land surface is the ratio of the radiant flux over the shortwave spectrum (approximately 200-3000nm) reflected from the earth’s surface to the incident flux. Similar to the different definitions of the “spectral reflectance” (BRDF, R-factor, hemispherical reflectance), the integrated albedo also comes in different versions, but for this project it suffices to find the hemispherical albedo. Albedo together with fAPAR plays an important role in the radiative energy balance of ecosystems and in the estimation of the carbon balance.

### WaPOR application  

Albedo is produced at both levels with a dekadal temporal resolution. They are not published through WaPOR, but are used as input for the calculation of [E and T](../WaPOR_data_components_and_methodology/AETI). Surface albedo varies in space and time as a result of processes such as changes in solar position, snowfall and changes in vegetation cover. A typical range for albedo of land areas is 0.1 to 0.4  

***Table 6:  Overview of the intermediate data component albedo***   

 | Data component | Unit | Range | Use                              | Temporal resolution |
|---------------- |------|-------|----------------------------------|---------------------|
| Surface Albedo  | -    | 0 - 1 | Used as input to produce E and T | Dekadal             |

### Methodology  
The conversion from narrowband to broadband albedo is done using predefined weights for each sensor, similar to the approach described by Liang et al (1999). For the calculation of the albedo a specific weight wi is assigned to each available spectral band i. These weights compensate for the uneven distribution of the incoming solar radiation over the spectrum. The final albedo is thus computed as ∑w<sub>j</sub>•r<sub>i</sub> (summation over the i bands), with ri and wi the spectral reflectance and weight of the i-th band. ∑wi = 1. 

The weights used are:   
•	[Sentinel-2](../Data_Sources/Sentinel-2):  b2 * 0.074 + b3 * 0.083 + b4 * 0.334 + b8 * 0.356 + 0.033  
•	[Landsat 5](../Data_Sources/Landsat):  b1 * 0.116 + b2 * 0.010 + b3 * 0.364 + b4 * 0.360 + 0.032  
•	[Landsat 7](../Data_Sources/Landsat): b1 * 0.085 + b2 * 0.057 + b3 * 0.349 + b4 * 0.359 + 0.033  
•	[Landsat 8](../Data_Sources/Landsat): b2 * 0.079 + b3 * 0.083 + b4 * 0.334 + b5 * 0.360 + 0.031  

### Processing approach  
#### Level 2 processing  

Surface Albedo is derived from [Sentinel-2](../Data Sources/Sentinel-2) L2A data simultaneously with the computation of NDVI. In short, after discarding invalid reflectance data, the albedo is computed at 10m resolution using the formula as described above. The resulting albedo time series is resampled to 100m and reprojected to lat/lon projection. This resampled time series is, together with NDVI, served to the smoother function which will first eliminate suspicious values based on NDVI and albedo thresholds (see NDVI for more details) and then apply a smoothing function. Albedo is specifically smoothed using linear interpolation to remove noise and fill missing values. The resulting cleaned time series is then resampled to a dekadal time interval.  

#### Level 3 processing  

At Level 3 surface albedo is based on Landsat and Sentinel-2 data. The Landsat data is first pre-processed to surface reflectance values, after which the surface albedo is derived using the weight function described above. Gaps due to cloud coverage and other sources of missing data are filled using a smoothing method based on the Savitzky-Golay filter (Chen et al. 2004). The method was originally developed by the authors to smooth out noise in NDVI time series and deal with cloud contamination by approaching the data to the higher NDVI envelope. The method used here was modified to approach the lower envelope of the albedo time series as cloud occurrence lowers the NDVI but increases the albedo. Smoothing also allows to correct for atmospheric variability and incidence angle. After smoothing, the instantaneous albedo is converted to dekadal output.  

### Challenges  

Similar to NDVI, albedo dekadal series are still perturbed by noise due to missing values and data errors, therefore the data are smoothed based on Swets et al (1999) to remove noise and missing values.