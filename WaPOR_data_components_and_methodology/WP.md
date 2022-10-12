*[Evapotranspiration (AETI)](../WaPOR_data_components_and_methodology/AETI), [Land Cover Classification (LCC)](../WaPOR_data_components_and_methodology/LCC), [Net Primary Productivity (NPP)](../WaPOR_data_components_and_methodology/NPP), [Precipitation (PCP)](../WaPOR_data_components_and_methodology/PCP), [Phenology (PHE)](../WaPOR_data_components_and_methodology/PHE), [Quality layers (QUAL)](../WaPOR_data_components_and_methodology/QUAL), [Reference Evapotranspiration (RET)](../WaPOR_data_components_and_methodology/RET), [Soil moisture (RSM)](../WaPOR_data_components_and_methodology/RSM), [Total Biomass Production (TBP)](../WaPOR_data_components_and_methodology/TBP) and [Water Productivity (WP)](../WaPOR_data_components_and_methodology/WP)*  

## Gross and Net Biomass Water Productivity (GBWP & NBWP) data components    

The gross biomass water productivity (GBWP) expresses the quantity of output ([above ground biomass production](../WaPOR_data_components_and_methodology/TBP)) in relation to the [total volume of water consumed](../WaPOR_data_components_and_methodology/AETI) in a given period (FAO, 2016). By relating biomass production to total evapotranspiration this indicator provides insights on the impact of vegetation development on consumptive water use and thus on water balance in a given domain.  

The net biomass water productivity (NBWP) expresses the quantity of output ([above ground biomass production](../WaPOR_data_components_and_methodology/TBP)) in relation to the volume of water beneficially consumed (by [canopy transpiration](../WaPOR_data_components_and_methodology/AETI)) in the year, and thus net of soil evaporation. Contrary to gross water productivity, net water productivity is particularly useful in monitoring how effectively vegetation (and, more importantly, crops) uses water to develop biomass (and thus yield).   

### WaPOR data component  
Gross biomass water productivity is calculated and made available through WaPOR on seasonal basis at level 2 and level 3.  

***Table x: Overview of Biomass Water productivity data components***  

|Data component	|Unit	|Range	|Use	|Temporal resolution|
|--|--|--|--|--|
|GBWP 	|kg/m³	|0 to 6<br>(values observed in WaPOR study area, theoretical range could go up to 25) 	|Measures quantity of dry biomass output in relation to consumptive water use	|seasonal (further aggregated to user-defined)|
|NBWP 	|kg/m³	|0 to 6	|Measures quantity of dry biomass output in relation to transpiration (or beneficial water consumption)	|annual|

### Methodology  

The calculation of gross biomass water productivity is as follows:  

![WP1.png](https://bitbucket.org/repo/LbaLA5k/images/3879207766-WP1.png)  

where TBP is Total Biomass Production in kgDM/ha. E is evaporation, T is transpiration and I is interception, all in mm.   

Calculating GBWP requires input from above ground biomass production, evaporation, transpiration and interception and phenology if calculated on seasonal time step.  

The calculation of net biomass water productivity is as follows:  

![WP2.png](https://bitbucket.org/repo/LbaLA5k/images/1333616109-WP2.png)  

where TBP is Total Biomass Production in kgDM/ha and T is transpiration in mm.  

Calculating GCWP requires input from phenology, above ground biomass production, harvest index as well as  actual evaporation, interception and transpiration.