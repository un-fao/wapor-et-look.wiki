*[CERES](./Data_Sources/CERES), [CHIRPS](./Data_Sources/CHIRPS), [Copernicus DEM](./Data_Sources/CopernicusDEM), [(Ag)ERA5](./Data_Sources/ERA5), [FengYun](./Data_Sources/FengYun), [GEOS-5](./Data_Sources/GEOS-5), [MSG](./Data_Sources/MSG), [Landsat](./Data_Sources/Landsat),
[Sentinel-2](./Data_Sources/Sentinel-2), [Sentinel-3](./Data_Sources/Sentinel-3) and [VIIRS](./Data_Sources/VIIRS)*  

## Sentinel-2  

The Sentinel-2 satellites are together with Landsat the primary source for optical data at 100m (L2) and 30m (L3). Sentinel-2 is a European wide-swath, high-resolution, multi-spectral imaging mission. Currently, two satellites are in orbit (Sentinel-2A and Sentinel-2B), flying in the same orbit but with a 180 degrees phase difference. The MSI sensor samples 13 spectral bands, with four bands at 10m, six bands at 20m and three bands at 60m spatial resolution. Sentinel-2A has been in orbit since 23 June 2015, and Sentinel-2B launched on 7 March 2017, together providing a five-daily global coverage.  

### Purpose of data  
Sentinel 2 satellites are used for both WaPOR L2 (resampled to 100m) and L3 (resampled to 30m) to produce the following data components:  
‐	[NDVI](../Intermediate_Data_Components/NDVI)/[fAPAR](../Intermediate_Data_Components/fAPAR) composites for Level 2  
‐	[NDVI](../Intermediate_Data_Components/NDVI)/[fAPAR](../Intermediate_Data_Components/fAPAR) composites for Level 3  
‐	[Surface albedo](../Intermediate_Data_Components/ALB) for Level 2  
‐	[Surface albedo](../Intermediate_Data_Components/ALB) for Level 3  
‐	[Land Cover and Crop Classification](../WaPOR_data_components_and_methodology/LCC) at Level 3  
‐	Paddy rice mapping at Level 2 (only for Sri Lanka)  
‐	Thermal sharpening at Level 2  

### Approach  
Both Sentinel-2A and 2B data is used.  

| Band | Resolution | Central Wavelength | Description                      | Application                        |
|------|------------|--------------------|----------------------------------|------------------------------------|
| B1   | 60 m       | 443 nm             | Ultra blue (Coastal and Aerosol) |                                    |
| B2   | 10 m       | 490 nm             | Blue                             | ALB, thermal sharpening, LCC       |
| B3   | 10 m       | 560 nm             | Green                            | ALB, thermal sharpening, LCC       |
| B4   | 10 m       | 665 nm             | Red                              | NDVI, ALB, thermal sharpening, LCC |
| B5   | 20 m       | 705 nm             | Visible and Near Infrared (VNIR) | thermal sharpening                 |
| B6   | 20 m       | 740 nm             | Visible and Near Infrared (VNIR) |                                    |
| B7   | 20 m       | 783 nm             | Visible and Near Infrared (VNIR) |                                    |
| B8   | 10 m       | 842 nm             | Visible and Near Infrared (VNIR) | NDVI, ALB, thermal sharpening, LCC |
| B8a  | 20 m       | 865 nm             | Visible and Near Infrared (VNIR) |                                    |
| B9   | 60 m       | 940 nm             | Short Wave Infrared (SWIR)       |                                    |
| B10  | 60 m       | 1375 nm            | Short Wave Infrared (SWIR)       |                                    |
| B11  | 20 m       | 1610 nm            | Short Wave Infrared (SWIR)       | thermal sharpening                 |
| B12  | 20 m       | 2190 nm            | Short Wave Infrared (SWIR)       | thermal sharpening                 |

**Level 2 thermal sharpening:** Sentinel-2 L2A data is used to produce 100m resolution features to predict land surface temperature (thermal sharpening procedure). These features are based on individual bands and on indices that combine 2 or more Sentinel-2 bands.  

**Level 2 data production:** Level 2 uses Sentinel-2 L2A which represents Bottom-Of-Atmosphere reflectances in cartographic geometry. These images are thus already atmospherically corrected with the Sen2Cor atmospheric correction methodology.  

**Level 3 data production:** The Sentinel-2 satellites are together with Landsat the primary source for 30m optical data. The Level 3 uses both Sentinel-2 L1C top of atmosphere reflectances and L2A bottom of atmosphere reflectances data, depending on its availability. For both L1c and L2a data the cloud masking is done manually to ensure a maximum amount of data is made available and clouds are minimized. The Sentinel-2 L1C data is atmospherically and topographic corrected using an in-house package ATCOR which is very similar to the Sen2cor approach used for Sentinel-2 L1C.  

### Challenges  
The operational use of Sentinel-2 at a continental scale comes with a few challenges. One is the large amount of data. A total of 4250 tiles need to be processed to cover Africa, the Near East and Sri Lanka With each tile approximately 800 MB large, and with approximately 2 images are available per dekad, a total of 6.8 TB of input data is generated per dekad. To handle these data volumes, the resampling of 10m to 100m data could be done in the cloud. The European Commission has deployed cloud-based platforms to provide centralised access to the Sentinel-2 data, as well as processing tools, i.e. the DIAS, or Data and Information Access Services. An agile set-up is used, enabling an easy switch between data platforms in case there are stability/data availability issues on a certain platform.   

Another challenge when producing time series is the high cloud cover that occurs over certain areas.  

### Alternative sources  
For level 2 the Sentinel-2 satellites are the best currently available at the sub-100m resolution. No alternatives are currently foreseen. Proba-V has been discontinued. [Landsat](../Data_Sources/Landsat) is not considered as a viable high resolution alternative, due to its low revisiting time. The other alternative would be to resample a lower resolution source to a higher resolution, for example MODIS, [VIIRS](../Data_Sources/VIIRS) or Sentinel-3. However, this would result in reduced quality of the final product.  

For level 3 alternative sources are Landsat, and potentially ASTER or CBERS.