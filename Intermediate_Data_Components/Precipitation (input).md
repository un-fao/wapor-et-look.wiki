*[Albedo](./ALB), [fAPAR](./fAPAR), [Land Surface Temperature](./LST), [Light Use Efficiency (LUE)](./LUE), [NDVI ](./NDVI), [Precipitation](./Precipitation), [Solar radiation](./SolarRadiation), [Statics](./Statics) and [Weather data](./Weather)*  
## Precipitation  

Rainfall estimates are used as follows:  
- Delivery of [L1 PCP](Precipitation%20(output)), and  
- Input for estimating [Interception](Actual%20Evapotranspiration%20and%20Interception) at all levels.  

***Table 11:  Overview of the precipitation data component***  

|Data component	|Unit	|Range	    |Use	                                                    |Temporal resolution|
|--             |--     |--         |--                                                         |--                 |
|PCP	        |mm	    |0 - 100	|WaPOR data component and input to estimate interception	|Daily              |

The Climate Hazards Group InfraRed Precipitation with Station data ([CHIRPS](CHIRPS)) dataset is used to provide the [L1 Precipitation](Precipitation%20(output)) data. The [IMERG](IMERG) precipitation product is used to estimate [Interception](Actual%20Evapotranspiration%20and%20Interception) and to fill gaps in the [CHIRPS](CHIRPS) dataset dataset.