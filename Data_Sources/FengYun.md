*[CERES](./Data_Sources/CERES), [CHIRPS](./Data_Sources/CHIRPS), [Copernicus DEM](./Data_Sources/CopernicusDEM), [(Ag)ERA5](./Data_Sources/ERA5), [FengYun](./Data_Sources/FengYun), [GEOS-5](./Data_Sources/GEOS-5), [MSG](./Data_Sources/MSG), [Landsat](./Data_Sources/Landsat),
[Sentinel-2](./Data_Sources/Sentinel-2), [Sentinel-3](./Data_Sources/Sentinel-3) and [VIIRS](./Data_Sources/VIIRS)*  

## FengYun  

Atmospheric transmissivity determines the fraction of solar radiation that transverses through the atmosphere and reaches the Earth’s surface. Cloud cover information is used to quantify the transmissivity of the atmosphere for shortwave solar radiation. The Chinese meteorological satellites FengYun, or FY in acronym, take place in series. The FengYun GEO satellites FY-2 have VISSR-II and SEM instruments and provide a Surface Solar Irradiance (SSI) product.  

### Purpose of data  

The Feng Yun SSI product is used to calculate daily transmissivity which, in turn, is used to produce the [solar radiation data](../Intermediate_Data_Components/SolarRadiation) component for all levels.  

### Approach  

[MSG](../Data_Sources/MSG) shortwave radiation product is not available for Sri Lanka. The [CERES product](../Data_Sources/CERES) is used as an alternative for Sri Lanka but not available NRT. For this reason Feng Yun 2-H is used for NRT processing of Sri Lanka. The Feng Yun 2-H (and its alternatives 2-G and 2-F) have a 1 degree spatial resolution and have a latency of 1 day.  

### Challenges  

The FY-2 SSI products are of uncertain quality and it has been observed that data varies between satellite versions. For this reason only the most recent system (2-H) is used. Only in the case of gaps Feng Yun 2-G is used as an alternative. FengYun 2-F was discontinued in April 2022.  

Also the SSI product is only available by manual download which limits its operational application.  

### Alternative sources  

[ERA5](../Data_Sources/ERA5) has a solar radiation flux product that could serve as a backup.