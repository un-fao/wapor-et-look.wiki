*in progress*
## Net Primary Production (NPP) data component

Net Primary Production (NPP) is a fundamental characteristic of an ecosystem, expressing the conversion of carbon dioxide into biomass driven by photosynthesis. NPP is part of a family of definitions describing the carbon fluxes between the ecosystem and the atmosphere. Gross Primary Production (GPP) represents the carbon uptake by the standing biomass due to photosynthesis. NPP is the GPP minus autotrophic respiration, the losses caused by the conversion of basic products (glucose) to higher-level photosynthates (starch, cellulose, fats, proteins) and the respiration needed for the maintenance of the standing biomass. NEP or Net Ecosystem Production also accounts for the contribution of soil respiration, i.e. the re-conversion to CO2 of leaf and other litter by soil micro-flora. Finally, subtracting the losses due to disturbance and anthropogenic removals gives the Net Biome Production (NBP). Below figure shows a schematic overview of carbon fluxes.

![NPP_fluxes.jpg](https://bitbucket.org/repo/LbaLA5k/images/2754965515-NPP_fluxes.jpg)  

***Figure x: The component fluxes and processes in ecosystem productivity. GPP: Gross Primary Production, NPP: Net Primary Production, NEP: Net Ecosystem Production, NBP: Net Biome Production (Valentini, 2003)***  

### WaPOR data component  

The Net Primary Production component (NPP) is produced using the same processing chain at all resolution levels. The data are delivered on a dekadal basis at all levels, where pixel values represent the average daily net primary production for that specific dekad in gC/m<sup>2</sup>/day. In some cases, such as for agricultural purposes, it is more appropriate to measure Dry Matter Production (DMP, in kgDM/ha/day). NPP can be converted to DMP using a constant scaling factor of 0.45 gC/gDM (Ajtay et al., 1979). Therefore 1 gC/m<sup>2</sup>/day (NPP) = 22.222 kgDM/ha/day (DMP). Typical values for NPP within the region vary between 0 and 5.4 gC/m<sup>2</sup>/day (NPP), or 0 to 120 kgDM/ha/day (DMP), although higher values can occur (theoretically up to 320 kgDM/ha/day).  

***Table x:  Overview of NPP data component  

|Data component	| Unit | Range | Use | Temporal resolution|
|--|--|--|--|--|
|Net primary Production (NPP) |	gC/m<sup>2</sup>/day | 0-5.4 (typical values in region of interest)<br>0-13.5 (theoretical range) | Indicates the conversion of carbon dioxide into biomass driven by photosynthesis; Used to calculate TBP data component|dekadal|

Calculating NPP requires daily input from Weather data (Tmin/Tmax) and Solar radiation, as well as dekadal inputs from fAPAR and Soil moisture stress. Land Cover is an indirect input as Light Use Efficiency (LUE) is land cover specific. NPP is in turn used as input to compute total aboveground biomass production.  

### Methodology  

NPP is derived from satellite imagery, land cover information and meteorological data. The core of the methodology has been detailed in Veroustraete et al. (2002), whilst the practical implementation is described in Eerens et al. (2004). These methodologies were improved within the framework of the Copernicus Global Land Component  ((http://land.copernicus.eu/global/products/dmp), the most important change being the incorporation of biome-specific light use efficiencies (LUEs). WaPOR applies this updated methodology. Specifically for WaPOR, two additional changes were made: (i) a reduction factor for soil moisture stress (SM) that accounts for short-term water deficiency was added, and (ii) the application of light use efficiencies (LUEs) specific to the type of natural vegetation and the type of crops classified within WaPOR. More information on the computation of this soil moisture stress factor and more details on LUEs can be found in the relevant documentation.  

The method to compute Net Primary Production is based on Monteith (1972), which describes ecosystem productivity in response to solar radiation. The full equation as adopted in WaPOR is expressed in below equation. In the following sections, several factors of this equation are further elaborated upon.  

![NPP1.png](https://bitbucket.org/repo/LbaLA5k/images/1553960584-NPP1.png)  

Where:  
NPP	=	Net Primary Production [gC/m²/day]  
Sc	=	Scaling factor from DMP to NPP	(=0.045) [-]  
R<sub>s</sub>	=	Total shortwave incoming radiation [GJT/ha/day]  
&varepsilon;<sub>p</sub>	=	Climate efficiency (0.48) [JP/JT]  
fAPAR	=	Fraction of photosynthetically active radiation absorbed by green vegetation [JPA/JP]   
SM	=	Soil moisture stress reduction factor  
&varepsilon;<sub>lue</sub>	=	Light use efficiency (DM=Dry Matter) at optimum conditions [kgDM/GJPA]  
&varepsilon;<sub>_T</sub>	=	Normalized temperature effect [-]  
&varepsilon;<sub>CO2</sub>	=	Normalized CO2 fertilization effect [-]  
&varepsilon;<sub>AR</sub>	=	Fraction kept after autotrophic respiration, equals to 0.5 [-]  
&varepsilon;<sub>RES</sub>	=	Fraction kept after residual effects (including soil moisture stress)[-]  
&epsilon;