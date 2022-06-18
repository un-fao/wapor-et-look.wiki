## Precipitation (PCP) data component  
Daily total [precipitation](../Intermediate_Data_Components/Precipitation) (in mm) is provided using [CHIRPS](../Data_Sources/CHIRPS) data, an existing external data source that combines satellite observations with global models and measurements at local stations.   

The daily precipitation data has a resolution of approximately 5km (0.05°).  It is delivered as a L1 data component but is also used as input to the E, T and I data components at level 2 and 3.  

***Table x: Overview of Precipitation data component***  

|Data component	|Unit	|Range	|Use	|Temporal resolution|
|--|--|--|--|--|
|Precipitation (PCP)	|mm/day		|Provides rainfall estimates, input to calculate interception	|daily|  

The data are checked for data gaps, and where these occur in areas that are important to WaPOR, e.g. agricultural areas, such gaps are filled with another suitable and comparable dataset.