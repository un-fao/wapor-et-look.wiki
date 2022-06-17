## Complementary Quality data layers  

Quality layers indicate the quality of external data used to produce a data layer.  

### WaPOR data components  

WaPOR provides quality layers for the NDVI and LST inputs and the LCC data component:  
* - Quality of NDVI: a decadal layer at both L2 and L3 that indicates the quality of external data used to produce the NDVI. 
* - Quality of NDVI long term: a single layer that indicates the long term quality of external data used to produce the NDVI  
* - Quality of LST: a decadal layer at L2 that indicates the quality of the Land Surface Temperature (LST) data  
* - Quality of LCC: a seasonal layer at L3 that indicates the quality of the Land cover classification  
* 
The NDVI quality layer not only represents the quality for the NDVI, but also for Evapotranspiration, fAPAR and NPP as these are calculated using the NDVI composites as input. LST is used to produce the decadal soil moisture stress data composites and thus has impact on the quality of evapotranspiration and biomass outputs.
Table 24:  Overview of NDVI intermediate data component and complementary quality layer
Data component	Unit	Range	Use	Temporal resolution
NDVI Quality layer	days		Indicates quality of NDVI composite for a specific dekad.	Dekadal
NDVI Quality layer (combined)	%	0-100	Indicates quality of NDVI for the entire time period of the data component.	1x
Land Surface Temperature Quality layer	Days	1-365	Indicates the quality of the Soil Moisture Stress intermediate data component which is used as an input to produce NPP, E and T	Dekadal
Land Cover Classification Quality	%	0-100, flags 241	Indicates the quality of the original ML classifier and whether a pixel was relabelled during post-processing.	Seasonal (Level 3) and Annual (Level 2)

Methodology