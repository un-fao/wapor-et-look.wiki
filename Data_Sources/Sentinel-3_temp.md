[CHIRPS](./CHIRPS), [Copernicus DEM](./CopernicusDEM), [(Ag)ERA5](./ERA5), [GEOS-5](./GEOS-5), [Landsat](./Landsat), [MSG](./MSG), [Sentinel-2](./Sentinel-2), [VIIRS](./VIIRS) and [WorldCover](./WorldCover)*  

## Sentinel-3  

The Sentinel-3 SLSTR instrument is a potential back up for the [Land Surface Temperature (LST)](../Intermediate_Data_Components/LST) data at level 1 and optical data at level 1 and 2.  

### Purpose of the data  

Sentinel-3 data could complement VIIRS for the production of the following data component:  
 - [Land Surface Temperature](./Intermediate_Data_Components/LST) for level 1.    
 - Input to the thermal sharpening procedure to produce [soil moisture](../WaPOR_data_components_and_methodology/RSM) stress for level 2 and 3.   
 - [NDVI](../Intermediate_Data_Components/NDVI)/[fAPAR](../Intermediate_Data_Components/fAPAR) composites for Level 1  
 - [Surface albedo](../Intermediate_Data_Components/ALB) for Level 1  

### Approach  

The Sentinel-3 mission delivers operational ocean and land observation services. Sentinel-3A was launched on 16 February 2016 and Sentinel-3B was launched on 25 April 2018. The spacecrafts carries four main instruments: Ocean and Land Colour Instrument (OLCI), Sea and Land Surface Temperature Instrument (SLSTR), SAR Radar Altimeter (SRAL) and Microwave Radiometer (MWR). The two in-orbit satellites result in a revisit time of less than two days for OLCI and less than one day for SLSTR at the equator.  

Sentinel-3 level-2 products based on the OLCI instrument are organised into two independent processes, one for water and one for land. The land branch provides a global vegetation index and terrestrial chlorophyll index but no reflectances. For the calculation of albedo, level-1 products on reflectance will be required.  

WaPOR could use the OLCI level  the SLSTR level 2 LST product (S3*_SL_2_LST)  that provides land surface parameters at 1km. It contains a  measurement file with LST values and associated ancillary parameters. This product is based on channels S7, S8 and S9 (3.7, 10.85 and 12 µm) and is available Near Real-Time (NRT) in less than 3 hours after acquisition and in Non-Time Critical (NTC) modus, delivered not later than 1 month after acquisition but typically available within 24-48 hours.  

These products can be downloaded from the ESA Copernicus Open Access Hub (https://scihub.copernicus.eu).  

### Challenges  

The spatial resolution of Sentinel-3 LST (1km) is low compared to VIIRS LST (375m). A thermal sharpening procedure is essential.   
 
### Alternative sensors  

In case of failure of the Sentinel-3 sensors, the following back-ups could be used, listed in order of importance:  
 ‐ The Visible Infrared Imaging Radiometer Suite (VIIRS) instrument provides daily LST products at 750m and daily brightness temperature data at 375m  
 ‐ MODIS Land Surface Temperature and Emissivity (LST/E) products provide per-pixel temperature and emissivity values on a daily basis at 1 km spatial resolution. Both Aqua ad Terra MODIS have reached the end of its design life but are still operational.