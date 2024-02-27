*[Albedo](./ALB), [fAPAR](./fAPAR), [Land Surface Temperature](./LST), [Light Use Efficiency (LUE)](./LUE), [NDVI ](./NDVI), [Precipitation](./Precipitation), [Solar radiation](./SolarRadiation), [Statics](./Statics) and [Weather data](./Weather)*  
## Precipitation  

Rainfall estimates are used as follows:  
- Delivery of [L1 PCP](../WaPOR_data_components_and_methodology/PCP), and  
- Input for estimating [Interception](../WaPOR_data_components_and_methodology/AETI) at all levels.  

***Table 11:  Overview of the precipitation data component***  

|Data component	|Unit	|Range	    |Use	                                                    |Temporal resolution|
|--             |--     |--         |--                                                         |--                 |
|PCP	        |mm	    |0 - 100	|WaPOR data component and input to estimate interception	|Daily              |

The L1 Precipitation data component is derived from the Climate Hazards Group InfraRed Precipitation with Station data ([CHIRPS](../Data_Sources/CHIRPS)) dataset. For estimating [Interception](../WaPOR_data_components_and_methodology/AETI), the (IMERG)[(../Data_Sources/IMERG) precipitation product is used. Furthermore IMERG is used to fill gaps in the L1 PCP dataset.