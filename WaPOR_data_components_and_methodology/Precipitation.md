*[Evapotranspiration (AETI)](../WaPOR_data_components_and_methodology/AETI), [Land Cover Classification (LCC)](../WaPOR_data_components_and_methodology/LCC), [Net Primary Productivity (NPP)](../WaPOR_data_components_and_methodology/NPP), [Precipitation (PCP)](../WaPOR_data_components_and_methodology/PCP), [Phenology (PHE)](../WaPOR_data_components_and_methodology/PHE), [Quality layers (QUAL)](../WaPOR_data_components_and_methodology/QUAL), [Reference Evapotranspiration (RET)](../WaPOR_data_components_and_methodology/RET), [Soil moisture (RSM)](../WaPOR_data_components_and_methodology/RSM), [Total Biomass Production (TBP)](../WaPOR_data_components_and_methodology/TBP) and [Water Productivity (WP)](../WaPOR_data_components_and_methodology/WP)*   

## Precipitation (PCP) data component  
Daily total [precipitation](../Intermediate_Data_Components/Precipitation) (in mm) is provided using [CHIRPS](../Data_Sources/CHIRPS) data, an existing external data source that combines satellite observations with global models and measurements at local stations.   

The daily precipitation data has a resolution of approximately 5km (0.05°).  It is delivered as a L1 data component but is also used as input to the E, T and I data components at level 2 and 3.  

***Table x: Overview of Precipitation data component***  

|Data component	|Unit	|Range	|Use	|Temporal resolution|
|--|--|--|--|--|
|Precipitation (PCP)	|mm/day		|Provides rainfall estimates, input to calculate interception	|daily|  

The data are checked for data gaps and these gaps are filled with the [IMERG Precipitation](../Data_Sources/IMERG) dataset. The following dates are currently filled:  
- 2023/04/29  
- 2023/04/30  
- 2023/10/17  
- 2023/10/30  
- 2023/11/02