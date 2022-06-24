*[Albedo](./Intermediate_Data_Components/ALB), [fAPAR](./Intermediate_Data_Components/fAPAR), [Land Surface Temperature](./Intermediate_Data_Components/LST), [Light Use Efficiency (LUE)](./Intermediate_Data_Components/LUE), [NDVI ](./Intermediate_Data_Components/NDVI), [Precipitation](./Intermediate_Data_Components/Precipitation), [Solar radiation](./Intermediate_Data_Components/SolarRadiation), [Statics](./Intermediate_Data_Components/Statics) and [Weather data](./Intermediate_Data_Components/Weather)*  

## fAPAR

fAPAR is the fraction of photosynthetically active radiation (400-700nm) that is absorbed by the vegetation canopy (when only absorption by living leaves is taken into account, it is referred to as ‘green’ fAPAR).  fAPAR values range from 0 to 1. Together with [albedo](../Intermediate_Data_Components/ALB), fAPAR plays an important role in the radiative energy balance of ecosystems and in the estimation of the carbon balance.  

### WaPOR application

fAPAR is produced at both levels with a dekadal temporal resolution. It is not published through WaPOR, but is input to various data components, e.g. [NPP](../WaPOR_data_components_and_methodology/NPP), [E, T](../WaPOR_data_components_and_methodology/AETI) and [soil moisture](../WaPOR_data_components_and_methodology/RSM).   

***Table 7:  Overview of the intermediate data component fAPAR***  

| Data component | Unit | Range | Use                                          | Temporal resolution |
|----------------|------|-------|----------------------------------------------|---------------------|
| fAPAR          | -    | 0-1   | Used as input to NPP, E, T and soil moisture | Dekadal             |  

### Methodology
fAPAR at Level 2 and 3 is estimated using a direct relationship between the [NDVI](../Intermediate_Data_Components/NDVI) and a global fAPAR product, as shown in the equation below. This equation has been derived using polynomial regression between NDVI and the Copernicus fAPAR product. As smoothed and gap-filled NDVIs are used as input, no further processing of the fAPAR is needed.   
-	fAPAR = 7.110NDVI4 – 12.436NDVI3 + 7.055NDVI2 – 0.387NDVI – 0.0037