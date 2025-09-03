*[Evapotranspiration (AETI)](Actual%20Evapotranspiration%20and%20Interception), [Land Cover Classification (LCC)](../WaPOR_data_components_and_methodology/LCC), [Net Primary Productivity (NPP)](Net%20Primary%20Production), [Precipitation (PCP)](Precipitation%20(output)), [Phenology (PHE)](../WaPOR_data_components_and_methodology/PHE), [Quality layers (QUAL)](Data%20Quality%20Layers), [Reference Evapotranspiration (RET)](Reference%20Evapotranspiration), [Soil moisture (RSM)](Relative%20Root%20Zone%20Soil%20Moisture), [Total Biomass Production (TBP)](Total%20Biomass%20Production) and [Water Productivity (WP)](Water%20Productivity)*   

## Precipitation (PCP) data component  
Daily total [precipitation](Precipitation%20(input)) (in mm) is provided using [CHIRPS](CHIRPS) data, an existing external data source that combines satellite observations with global models and measurements at local stations.   

The daily precipitation data has a resolution of approximately 5km (0.05°).  It is delivered as a L1 data component but is also used as input to the E, T and I data components at level 2 and 3.  

***Table x: Overview of Precipitation data component***  

|Data component	|Unit	|Range	|Use	|Temporal resolution|
|--|--|--|--|--|
|Precipitation (PCP)	|mm/day		|Provides rainfall estimates, input to calculate interception	|daily|  

The data are checked for data gaps and these gaps are filled with the [IMERG Precipitation](IMERG) dataset. The following dates are currently filled:  
- 2023/04/29  
- 2023/04/30  
- 2023/10/17  
- 2023/10/30  
- 2023/11/02