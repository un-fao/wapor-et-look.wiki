*[Albedo](./ALB), [fAPAR](./fAPAR), [Land Surface Temperature](./LST), [Light Use Efficiency (LUE)](./LUE), [NDVI ](./NDVI), [Precipitation](./Precipitation), [Solar radiation](./SolarRadiation), [Statics](./Statics) and [Weather data](./Weather)*  

## fAPAR

fAPAR is defined as the fraction of photosynthetically active radiation (400-700nm) that is absorbed by the vegetation canopy when only absorption by living leaves is taken into account, which is referred to as ‘green’ fAPAR.  fAPAR values range from 0 to 1. Together with [albedo](../Intermediate_Data_Components/ALB), fAPAR plays an important role in the radiative energy balance of ecosystems and in the estimation of the carbon balance.  

### WaPOR application

fAPAR is produced at both levels with a dekadal temporal resolution. It is not published through WaPOR, but is input to various data components, e.g. [NPP](../WaPOR_data_components_and_methodology/NPP), [E, T](../WaPOR_data_components_and_methodology/AETI) and [soil moisture](../WaPOR_data_components_and_methodology/RSM).   

***Table 7:  Overview of the intermediate data component fAPAR***  

| Data component | Unit | Range | Use                                          | Temporal resolution |
|----------------|------|-------|----------------------------------------------|---------------------|
| fAPAR          | -    | 0-1   | Used as input to NPP, E, T and soil moisture | Daily               |  

### Methodology
fAPAR is estimated using a direct relationship between the [NDVI](../Intermediate_Data_Components/NDVI) and a global fAPAR product, as shown in the equation below. This equation has been derived using polynomial regression between NDVI and the Copernicus fAPAR product. As smoothed and gap-filled NDVIs are used as input, no further processing of the fAPAR is needed.   
-	fAPAR = 7.110NDVI<sup>4</sup> – 12.436NDVI<sup>3</sup> + 7.055NDVI<sup>2</sup> – 0.387NDVI – 0.0037