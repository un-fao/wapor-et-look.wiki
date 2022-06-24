*[CERES](./Data_Sources/CERES), [CHIRPS](./Data_Sources/CHIRPS), [Copernicus DEM](./Data_Sources/CopernicusDEM), [(Ag)ERA5](./Data_Sources/ERA5), [FengYun](./Data_Sources/FengYun), [GEOS-5](./Data_Sources/GEOS-5), [MSG](./Data_Sources/MSG), [Landsat](./Data_Sources/Landsat),
[Sentinel-2](./Data_Sources/Sentinel-2), [Sentinel-3](./Data_Sources/Sentinel-3) and [VIIRS](./Data_Sources/VIIRS)*  

## Sentinel-3  

The Sentinel-3 SLSTR instrument is the secondary source for the [Land Surface Temperature (LST)](../Intermediate_Data_Components/LST) data at level 2.  

### Purpose of the data  

Land Surface Temperature data is used for the production of the following data component:  
 - Input to the thermal sharpening procedure to produce [soil moisture](../WaPOR_data_components_and_methodology/RSM) stress for Level 2   

### Approach  

The Sentinel-3 mission delivers operational ocean and land observation services. Sentinel-3A was launched on 16 February 2016 and Sentinel-3B was launched on 25 April 2018. The spacecrafts carries four main instruments: Ocean and Land Colour Instrument (OLCI), Sea and Land Surface Temperature Instrument (SLSTR), SAR Radar Altimeter (SRAL) and Microwave Radiometer (MWR). The two in-orbit satellites result in a revisit time of less than two days for OLCI and less than one day for SLSTR at the equator.  

WaPOR uses the SLSTR level 2 LST product (S3*_SL_2_LST)  that provides land surface parameters at 1km. It contains a  measurement file with LST values and associated ancillary parameters. This product is based on channels S7, S8 and S9 (3.7, 10.85 and 12 µm) and is available Near Real-Time (NRT) in less than 3 hours after acquisition and in Non-Time Critical (NTC) modus, delivered not later than 1 month after acquisition but typically available within 24-48 hours.  

These products can be downloaded from the ESA Copernicus Open Access Hub (https://scihub.copernicus.eu).  

### Challenges  

The spatial resolution of Sentinel-3 (1km) is very low compared to the required spatial resolution of L2 (100m). A thermal sharpening procedure is essential.  
 
### Alternative sensors  

In case of failure of the Sentinel-3 sensors, the following back-ups could be used, listed in order of importance:  
 ‐ The Visible Infrared Imaging Radiometer Suite (VIIRS) instrument provides daily LST products at 750m and daily brightness temperature data at 375m  
 ‐ MODIS Land Surface Temperature and Emissivity (LST/E) products provide per-pixel temperature and emissivity values on a daily basis at 1 km spatial resolution. Both Aqua ad Terra MODIS have reached the end of its design life but are still operational.