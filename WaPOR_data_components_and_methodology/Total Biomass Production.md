*[Evapotranspiration (AETI)](Actual%20Evapotranspiration%20and%20Interception), [Land Cover Classification (LCC)](../WaPOR_data_components_and_methodology/LCC), [Net Primary Productivity (NPP)](Net%20Primary%20Production), [Precipitation (PCP)](Precipitation%20(output)), [Phenology (PHE)](../WaPOR_data_components_and_methodology/PHE), [Quality layers (QUAL)](Data%20Quality%20Layers), [Reference Evapotranspiration (RET)](Reference%20Evapotranspiration), [Soil moisture (RSM)](Relative%20Root%20Zone%20Soil%20Moisture), [Total Biomass Production (TBP)](Total%20Biomass%20Production) and [Water Productivity (WP)](Water%20Productivity)*  

## Total biomass production (TBP) data component  

Total Biomass Production (TBP) is defined as the sum of the above-ground dry matter produced for a given year. 

### WaPOR data components  

The Total Biomass Production (TBP) represents the total biomass production in a given year and is delivered at all levels. It is calculated by dekad and summarized as annual total.

TBP is a good indicator for crop yield forecasting/estimation because it integrates three important aspects: the current vegetation status (via [fAPAR](Photosynthetically%20Active%20Radiation), which is included in NPP computation), the meteorological influences (also via NPP) and the ‘history’. TBP, expressed in kgDM/ha, typically ranges between 0 and 45 on a daily basis, although higher values are possible. As the TBP is an integration of the biomass production over time, its accuracy is closely related to the accuracy of the NPP.  

***Table x: Overview of TBP data component***  

|Data component	|Unit	|Range	    |Use	|Temporal resolution|
|--|--|--|--|--|
|TBP	        |kgDM/ha|0-20,000 for seasonal	|Total dry matter produced |seasonal|
  

### Methodology  

Total Biomass Production (TBP) is defined as the sum of the above-ground dry matter produced for a given year. TBP is expressed in kgDM/ha/day, and has thus different biomass units compared to NPP, with 1 gC/m<sup>2</sup>/day (NPP) = 22.222 kgDM/ha/day (DMP). The required inputs are the dekadal NPP values. 

TBP is then calculated as the sum of NPP, converted  into DMP units (kgDM/ha).

The equation to compute the seasonal TBP for a given pixel thus becomes:  

![TBP1.png](https://bitbucket.org/repo/LbaLA5k/images/1829155656-TBP1.png)  

where:  
- DMP(i) is the Dry Matter Production at dekad i, expressed in kgDM/ha/day.  
- Nd(i) is the number of days within each dekad, varying between 8 (end February) and 11.  
- The first term, &sum;N<sub>d</sub>(i), is needed to obtain the TBP sum in terms of kgDM/ha. Without it, one would obtain the mean.  


#### Functions and flowcharts    
TBP is produced by combining the information on the growing season with the dekadal NPP information.