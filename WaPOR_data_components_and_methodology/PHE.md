*[Evapotranspiration (AETI)](../WaPOR_data_components_and_methodology/AETI), [Land Cover Classification (LCC)](../WaPOR_data_components_and_methodology/LCC), [Net Primary Productivity (NPP)](../WaPOR_data_components_and_methodology/NPP), [Precipitation (PCP)](../WaPOR_data_components_and_methodology/PCP), [Phenology (PHE)](../WaPOR_data_components_and_methodology/PHE), [Quality layers (QUAL)](../WaPOR_data_components_and_methodology/QUAL), [Reference Evapotranspiration (RET)](../WaPOR_data_components_and_methodology/RET), [Soil moisture (RSM)](../WaPOR_data_components_and_methodology/RSM), [Total Biomass Production (TBP)](../WaPOR_data_components_and_methodology/TBP) and [Water Productivity (WP)](../WaPOR_data_components_and_methodology/WP)*  

## Phenology (PHE) data components  

Phenology indicates the cycle or season of a crop and, in this case, is defined by the dekad corresponding to the start, maximum and end of the growing season. This information can be derived from satellite-based vegetation index time series.  

### WaPOR data components  
The phenology data component is produced at level 2 and 3. The phenology for each growing season is delivered as three raster files of which the pixel values are expressed in dekad numbers. The first raster indicates the Start of Season (SOS), the second the Maximum (or peak) of Season (MOS) and the third represents the End of Season (EOS). With a maximum of 2 growing seasons annually, a full year is therefore described by 6 raster files.  

***Table x: Overview of the Phenology data component***  

|Data component	|Unit	|Range	|Use	|Temporal resolution|
|--|--|--|--|--|
|Phenology|dekad|1-108 <br>(where 36+3<EOS<72+3 and SOS1<MOS1<EOS1<SOS2<MOS2<EOS2)|It is used to calculate TBP and as input for the land cover classification (Level 2 and Level 3)|seasonal|

Phenology is produced using NDVI dekadal time series as input and is in turn used for generating the seasonal [total biomass production (TBP) product](../Data_Sources/VIIRS), for detection of irrigated agriculture in the L2 land cover product and for converting dekadal land cover products at level 3 to a seasonal product (Figure 1).  

### Methodology  
To determine the Start, Maximum and End of up to two seasons for a given calendar year (January - December) WaPOR applies a methodology that is based on the methods described by Van Hoolst et al. (2016) .This methodology can derive phenological information from a time series of dekadal vegetation index composites ([NDVI](../Intermediate_Data_Components/NDVI)). The input dekadal NDVI time series covers exactly three calendar years (3 x 36 = 108 dekads), with the target year in the middle. The output “dates” of the Start, Maximum and End of season are expressed in dekads, numbered from the start of the time series spanning 3 years (1-36 for the first year, 37-72 for the target year, 73-108 for the next year ).  

To accumulate the total biomass produced over a certain area, it is key to detect the number of growing seasons, and define the start and end of each growing season. This information is used calculate seasonal biomass production (Level 2 and 3). The workflow is given to go from the dekadal NDVI time series to the number of growing seasons within a calendar year, as well as their start and end. Important to note is that if a growing season spans over different calendar years, it is assigned to the year where the end of the growing season occurs.  

### Challenges  
Phenology outputs can be prone to some variability due to the inherent structure of the data and methodology. The quality of the NDVI time series plays a determining role in the outcome of the Phenology data component. Noise in the data can create local maxima/minima which can be mistaken for separate growing seasons. Phenology parameters also strongly depend on the definitions of the start/end of the growing season. This makes comparison with other data sources on start/end of growing season difficult.  

In the case of perennials such as orchards, it is likely that a SOS, MOS and EOS will not be identified since orchards cannot be directly distinguished in their phenological information. Where a clear growing season can be distinguished, such as for apples, this will be represented in the data. However, if no growing season can be distinguished as for most perennials, a ‘no season’ label is applied.  

Crops that grow longer than 12 calendar months (e.g. sugarcane) are also difficult to assign to a season.