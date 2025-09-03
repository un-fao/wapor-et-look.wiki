## Release Notes 
These notes relate to changes made in this wiki.

#### 3.0 2025/03/28
•	Update the table of light use efficienty (LUE) values for Level 3 areas. For all level 3 areas the LUE of cropland is used for herbaceous wetland to correct for misclassified cropland areas. The correction is applied to all level 3 areas in March 2025.
#### 3.0 2024/08/28
•	Updated the meteo source used in calculating RET.

#### 3.0 2024/02/27
•	Static layers added with link in description

#### 3.0 2024/02/12
•	Updated Pipeline description on PCP and RET spatial resolution and extent  
•	Added solar radiation and precipitation inputs to Pipeline description  
•	Tenacity factor to 2 (RSM)  
•	Soil resistance to -1.5 (AETI)  
•	Dynamic nd_max value (AETI)  


#### 3.0 2024/02/09
•	Updated Data Source Landsat (from primary to secondary source for most L3 areas)  
•	Added Data Source IMERG precipitation  
•	Updated Data Source VIIRS (inputs used)  
•	Added Data Source MODIS  
•	Improved Intermediate Statics text (added statics z_oro and z_coarse)  
•	Improved Intermediate Solar Radiation text (text on transmissivity)  


#### 3.0 2023/06/05
•	Remove CERES as input   
•	Remove Fengyun as input   
•	Updated description of (Ag)ERA5  
•	Updated sourcing link and description of GEOS-5  
•	Updated sourcing of MSG  
•	Updated preprocessing of Landsat (cloud masking)  
•	Updated preprocessing of Sentinel-2 (preparation of thermal sharpening inputs)  
•	Added reference to Kappa Mask in Sentinel-2 description  
•	Added description of VIIRS for L1 Albedo and NDVI  
•	Added description on atmospheric correction of VIIRS brightness temperature   
•	Replace land cover map inputs (World Cover)   
•	Updated values for minimum stomatal resistance and maximum obstacle height (World Cover))  
•	Updated thermal sharpening description  
•	Added information on Light Use Efficiency correction  
•	Updated smoothening procedure albedo   
•	Updated Light Use Efficiency section due to new land cover inputs  
•	Updated smoothening procedure NDVI    
•	Updated description of R0_bare and R0_full in Statics   
•	Quality layer units changed to dekads  

#### 3.0 2022/07/20
•	Emissivity estimates added to VIIRS

#### 3.0 2022/07/12
•	Updated and added albedo weights  

#### 3.0 2022/07/01
•	Replaced figures related to meteo.py (instantaneous_air_density.png and instantaneous_atmospheric_emissivity.png in RSM, meteo.png in RET, net_radation.png in AETI  

#### 3.0 2022/06/29  
•	Added functions to meteo.py to include functions on vapour pressure from dewpoint temperature

#### 3.0 2022/05/10
•	Daily AgERA5 meteorological data replaces GEOS-5 for final processing  
•	Hourly ERA5 meteorological data replaces GEOS-5 for final processing  
•	VIIRS LST replaces MODIS LST at level 2 and complements Landsat LST at level 3  
•	Sentinel-2 replaces Proba-V at level 2 and complements Landsat at level 3  
•	Sentinel-3 LST put in place as VIIRS LST backup  
•	L2 masks updated (0.05 degree buffer for land and 0.10 degree buffer for water)   
•	Statics lwslope and lwoffset for the calculation of longwave radiation have been recalibrated using ERA5 (previous calibration based on MERRA)   
•	fAPAR coefficients adapted  
•	Albedo weights adapted  
•	Thermal sharpening approach added for L2 and L3  
•	Aerodynamic resistance calculations for soil moisture adjusted  
•	Tenacity factor in soil moisture stress calculations can be adjusted (implementation depending on testing)   

