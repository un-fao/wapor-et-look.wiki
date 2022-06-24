*[Albedo](./Intermediate_Data_Components/ALB), [fAPAR](./Intermediate_Data_Components/fAPAR), [Land Surface Temperature](./Intermediate_Data_Components/LST), [Light Use Efficiency (LUE)](./Intermediate_Data_Components/LUE), [NDVI ](./Intermediate_Data_Components/NDVI), [Precipitation](./Intermediate_Data_Components/Precipitation), [Solar radiation](./Intermediate_Data_Components/SolarRadiation), [Statics](./Intermediate_Data_Components/Statics) and [Weather data](./Intermediate_Data_Components/Weather)*  

## NDVI   

The Normalized Difference Vegetation Index (NDVI) correlates well with the amount of photosynthetically active vegetation present and is therefore a measure of the greenness of the earth’s surface.  Since it only requires a red and near infrared (NIR) band, the NDVI is a commonly used vegetation index that can easily be derived using most multispectral sensors. NDVI values range between -1 and 1. Vegetated areas have positive values closer to 1, bare soil/artificial surfaces have values of around 0, and water has negative NDVI values.  

### WaPOR application  

Dekadal NDVI composites are produced and used internally as input for the computation of various data components, such as [fAPAR](../Intermediate_Data_Components/fAPAR), [E and T](../WaPOR_data_components_and_methodology/AETI). Furthermore it is used to characterize the temporal dynamics of vegetation conditions and hence to define the [start and end of a growing season](../WaPOR_data_components_and_methodology/PHE). NDVI can be derived from any sensor/platform that provides red and near infrared reflectances. For WaPOR version 3 NDVI is primarily based on [Sentinel-2](../Data_Sources/Sentinel-2) and [Landsat](../Data_Sources/Landsat).  

***Table 10:  Overview of NDVI intermediate data component (see also the chapter on quality layers)***  

|Data component	|Unit	|Range	|Use	|Temporal resolution|
|--|--|--|--|--|
|NDVI 	|-	|-1 to 1	|Measure of greenness of vegetation|dekadal|

### Methodology  
NDVI is based on the spectral reflectance of the red and near-infrared wavelengths. It is calculated as follows:  
![NDVI1.png](https://bitbucket.org/repo/LbaLA5k/images/1570836358-NDVI1.png)  

#### Level 2 preprocessing  

At Level 2 Sentinel-2 L2A reflectances are converted to dekadal NDVI composites in the following way:   
 - Pixels that cannot be used for NDVI calculations are flagged. Invalid observations are those for which the reflectance in the red or NIR wavelengths are either below 0 or above 1. In addition, pixels identified as water in the land-sea mask are dropped as well.  
 - The NDVI is computed at the native resolution of 10 m using the formula described above. At the same time, also Albedo is computed (see the Albedo section for the exact formula applied).  
The 10m NDVI product, originally projected in UTM, is resampled to 100 m and reprojected to lat/lon (WGS84) projection.  
 - The 100m NDVI images are fed, simultaneously with 100m albedo images, into our smoothing algorithm. This algorithm will first identify and remove invalid observations based on a set of NDVI and albedo thresholds. In short, all NDVI values smaller than 0.05 are removed. Next, additional cloudy observations are eliminated by identifying significant drops and subsequent rises in NDVI (so-called V-dips, after the shape of the resulting curve) and/or maxima in albedo. An NDVI minimum is flagged as invalid if half the difference of its positive and negative slope is greater than 0.01. Likewise, for albedo, a maximum slope threshold of 0.005 is applied. After removal of all invalid observations, the remaining observations are smoothed using the Whittaker smoothing algorithm (Atzberger & Eilers, 2011), which further filters noisy observations and fills missing values.   
 - After smoothing, the resulting time series are resampled to dekadal time interval. As a result of the smoothing step, the images are completely filled with valid data unless the gap between two valid observations is larger than 150 days. In the NDVI quality layer (xxx), an indication of the length of the filled gap is denoted, showing the reliability of the filled value.  

#### Level 3 preprocessing  

NDVI at Level 3 is based on both Sentinel-2 and Landsat bottom of atmosphere reflectance data. Once the Landsat and Sentinel-2 input data is pre-processed, the NDVI ratio is calculated using the Red and NIR bands of the Landsat data. The missing data in the NDVI time series (resulting from cloud masking) is then modelled using the gap-filling approach developed by Weiss, Daniel J., et al. (2014). This approach uses both spatial and temporal information within the Landsat-based NDVI time-series to fill the missing pixels. The noise in the filled NDVI time series is later smoothed out by applying the Savitzky–Golay filter method developed by Chen et al.  (2004). As a final step, dekadal NDVI composites are created from the smoothed NDVI inputs using a simple average method: a dekadal NDVI is calculated as the mean of the NDVI data falling within this dekad.  

### Challenges  

One of the main challenges when producing NDVI time series is the high cloud cover that occurs over certain areas. NDVI composites are produced to fill gaps and missing data that occur in the input satellite imagery. When an insufficient number of data observations are available within a composite period, the results of smoothing and gap filling are less accurate. Data layers that indicate the quality of each of the dekadal NDVI data composites are produced and should help the end user in correctly interpreting the data. The larger the gaps due to cloud coverage, the lower will be the accuracy of the prediction as a date as close as possible from the missing data should be used for resconstruction to ensure similar spectral characteristics.